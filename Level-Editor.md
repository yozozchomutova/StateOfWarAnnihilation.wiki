This tutorial explains how to work with *Level Editor* in *SOW: Annihilation:*

**[Overview]**
Basic Controls:
**W,S,A,D,E,Q** -> Camera movement
**Right mouse click** -> Camera rotation
**L-Shift** -> Camera movement boost
**H** -> Hide/Show big Yellow box

UI:

![image](https://user-images.githubusercontent.com/55143954/207182522-efb2066e-58e6-4ce2-8d6f-976577e05f91.png)

On map there's nothing much interesting, except big yellow box in the center of the map... This box indicates playable area. Everything inside box will be in game. Everything outside box, won 't be considered, when saving map and will be removed...

**1st step: Choose correct map size**
To change that, go to **Level** and you'll see **Terrain Size** option:

![image](https://cdn.discordapp.com/attachments/981683806291497001/993947284242976835/unknown.png)

By default, there's 128... The bigger number = bigger map, but also worse map quality... You can choose between range 1-999, however my recommendation is to go between 160-350 (depending how big map you want)... (If you're not sure, you can always change it later.... But also, do it before placing first **map objects**, because units and map objects won't change their position)
**2nd step: Edit terrain**
Click **Terrain Edit** and then **Start Edit**, which also adds you another 2 control elements:
**Left mouse click** -> Perform action (depending on what mode you have selected)
**L-Shift** -> (Used only in *Raise/Lower terrain* mode): Lower terrain

Adjust **Brush size** and **Brush strength** to your needs and go...
My Advice: Instead of raising and lowering whole your map manually, you can create one hill (height of hill depends on you), then switch into **Flatten (Terrain height)** mode, click & hold on your hill and move your mouse... This creates flat terrain, which will be useful later, when you'll be adding units to your map:

![image](https://media.discordapp.net/attachments/981683806291497001/993947411527520366/unknown.png?width=1192&height=670)

Another advice: Smooth your sharp edges. It will even look better in **Texture painting** part:

![image](https://media.discordapp.net/attachments/981683806291497001/993947516305420369/unknown.png?width=1440&height=627)

After you're all done satisfied with your terrain, simply press **End Edit**...
And don't forget to adjust **Water level**, if you are making level with water... Or adjust Water level after texture painting part. (Because water can interrupt you, )

**3rd step: Texture painting**
**Terrain paint** -> **Start paint**
There are 3 modes:
1. Draw textures (use that first)
2. Smooth textures (currently not working)
3.  Draw plants (use that as last)

Simply choose texture, readjust brush size and paint... (Alpha is not working yet)... It's better to first paint surface and then rocks, edges, cliffs, etc...
When drawing plants, you have to also set **Intensity** (bigger value = more plants)... There are no limitations with surfaces for placing (so you can place grass  even on snow)
After you're done, you can simply **End paint**...
In my case, my map currently looks like this:

![image](https://media.discordapp.net/attachments/981683806291497001/993947516305420369/unknown.png?width=1440&height=627)

**4th step: Map objects**
Simply select map object you want and place. (Hold mouse button for precise placing, unless you have **Drag to draw** checked)
With  **Buldoze mode** you're are removing these objects. **Spacing** is relevant only, if you have **Drag to draw** toggled... Bigger spacing = Bigger distance from last tree.

**5th step: Adding units**
When you open Units panel, you'll see this:

![image](https://media.discordapp.net/attachments/981683806291497001/993947516305420369/unknown.png?width=1440&height=627)

Add units as you like...

![image](https://media.discordapp.net/attachments/981683806291497001/993947516305420369/unknown.png?width=1440&height=627)

In my case, I use 128x128 map size and as you can see buildings are not very distant from each other (which is not good), so use bigger sizes than 128...

**6th step: Player properties**
Very last thing to do is to change player properties... To open special window, go to **Level** panel -> **Players** button...
There you can see different settings for different players... You can only change teams that have atleast 1 command center on map.. (In my case It's blue and green)
There you can change starting resources (money, research points), starting air forces and if they can build this turret or not... After you're done, hit **Ok**...

**7th step: Save your map**
And that's it... Now you can hit **Save**, name your map and save it...

Congrats! You've created a map... You can also share it on our discord....