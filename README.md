
from bot_token import TOKEN
import discord
from discord.ext import commands
from bot_logic import get_class

intents = discord.Intents.default()
intents.message_content = True

bot = commands.Bot(command_prefix='$', intents=intents)

@bot.event
async def on_ready():
    print(f'We have logged in as {bot.user}')

@bot.command()
async def hello(ctx):
    await ctx.send(f'Hi! I am a bot {bot.user}!')

@bot.command()
async def heh(ctx, count_heh = 5):
    await ctx.send("he" * count_heh)

@bot.command()
async def detect(ctx):
    await ctx.send("Algılama başladı dostumm.")
    if ctx.message.attachments:
        await ctx.send("Görsel algılandıı")
        for attachment in ctx.message.attachments:
            file_name=attachment. filename
            file_path= f"images/{file_name}"
            await attachment.save(f"images/{file_name}")
            await ctx.send("Dosyanı kaydettikk")
            name, score= get_class("converted_keras (3)/keras_model.h5","converted_keras (3)/labels.txt",file_path)
            await ctx.send(f"Bu bir {name.strip()}, bundan %{int(score*100)} kadar eminim")
            if name.strip()=="BRAZIL" :
                 await ctx.send("brezilyanın renkleri yeşil mavi sarıdır, daha fazla bilgi için ----->https://tr.wikipedia.org/wiki/Brezilya")
            elif name.strip()=="TURKIA" :
                 await ctx.send("Türkiye nin renkleri kırmızı beyazdır dıtdırırırırırırdıdıdıırrıır,daha fazla bilgi için---->https://tr.wikipedia.org/wiki/Türkiye")
            elif name.strip()=="SPAIN" :
                 await ctx.send("İspanyanın renkleri sarı kırmızı EN BÜYÜK GALATASARAY,daha fazla bilgi için---->https://tr.wikipedia.org/wiki/İspanya")
            elif name.strip()=="ITALY" :
                 await ctx.send("İtalyanın renkleri yeşil beyaz kırmızıdır,daha fazla bilgi için---->https://tr.wikipedia.org/wiki/İtalya")
            elif name.strip()=="MOROCCO" :
                 await ctx.send("Fasın renkleri yeşil kırmızıdır,daha fazla bilgi için---->https://tr.wikipedia.org/wiki/Fas")
            elif name.strip()=="FRANCE" :
                 await ctx.send("Fransanın renkleri mavi beyaz kırmızıdır,daha fazla bilgi için---->https://tr.wikipedia.org/wiki/Fransa")
            elif name.strip()=="GERMANY" :
                 await ctx.send("Almanyanın renkleri sarı kırmızı siyahtır EN BÜYÜK GALATASARAY,daha fazla bilgi için---->https://tr.wikipedia.org/wiki/Almanya")

            
    else:
        await ctx.send("Görsel ekler misin doostuum")


bot.run(TOKen)
