This is a wiki about how I designed CT5016's Assignment 2 Indian AdventureCore level. Unfortunately, no help or attempt to design Level 2 was made by the other member of the team, so it is only me performing this project.

# Design Research

## Tomb Raider (2013)
Since the theme of the level was around "adventurecore", which is an aesthetic intended to evoke many of the well-known "adventure" series such as Indiana Jones, I decided to look at one of the most famous adventure video game series: _Tomb Raider_. Inspired by Indiana Jones, Prince of Persia and early 3D games such as Ultima Underworld and Virtua Fighter, it was initially released in 1997. However, while initially very successful, later reboots of the series were poorly received due to various factors and the series was eventually given a full reboot by Crystal Dynamics in 2013 to great success.

In the game, Lara Croft, the main character, advances through a largely linear series of "hub and spoke" points, with the player's primary tasks being ammo management, third-person combat and negotiating the various obstacles placed in their way by the game. While the world of the game is technically an island and there are various semi-open world areas and a hub world that allow for backtracking, the game is ultimately designed to guide the player through a fixed series of story beats. Since the game is trying to go for a sort of "traditional" "swashbuckling" adventure vibe, many of the levels have very narrow spaces, with environmental storytelling (such as a collapsing environemntal formation) being used to enhance the emotional impact of scenes. The story of each level is played out as the player plays as part of the game's audio, which prevents immersion-breaking cutscenes and is an interesting idea that could be adapted by this level. 

<img width="1380" height="680" alt="image" src="https://github.com/user-attachments/assets/2eb557f4-67bc-4e08-ba44-c0f26036f0f9" />

_Lara Croft during a combat encounter in Tomb Raider (2013)_

## City Escape (Sonic Adventure 2; 2001)
Another source of inspiration was the first level of _Sonic Adventure 2_ (2001) which I had played not long before starting this project. In this level, Sonic, in a fortuitious series of events, escapes from a plane by quite literally diving out of it in a move that would be fatal for almost anyone else, which is taking him to be imprisoned after being framed for theft and destruction of property. While this is perhaps a slightly strange plot for a video game series ostensibly aimed at children, it is largely simply used as a plot device to justify giving him a piece of metal to use as a skateboard, having him run downhill and then be attacked by a giant truck. The level was built off of the extremely inclined streets of San Francisco, which was the sometime home of some of the original series' developers at the time. 

<img width="1058" height="1010" alt="image" src="https://github.com/user-attachments/assets/d80df7c4-f574-4626-9aae-000dd0edfb4d" />
_An example of the streets of San Francisco_

The level has Sonic running downhill on a skateboard, destroying cars with pure speed (bonus points and items are rewarded for ) before discarding of the skateboard and performing a platforming section before another short downhill section, with the aforementioned truck as added danger. There are many rings to incentivise risky behaviour; after completing this section the level is effectively completed. Although there are other missions which require the player to perform various other tasks to obtain further Emblems, they are not relevant to the level design. 

# Concept Analysis
After thinking about designs in previous games that I wanted to emulate, deciding on a blend of SA2 and Tomb Raider, it was required to harmonise the level concept that I had created with the theme specified in the assignment, which was Indian adventurecore. In order to do this, decided to study the architecture of Indian cities to blend it with the above concepts. India, being an extremely populous but relatively poor country, has some of the world's densest cities - Delhi exceeds 15,000 people per square kilometer, far higher than any comparable Western city. Since  India is an extremely diverse country, there is a lot of variation between different areas of India. Therefore I had to actually select an area or aspect of India that my level would be based off of - since I had already decided on an urban theme for the level after studying the design of City Escape in Sonic Adventure 2 (such as [this video](https://www.youtube.com/watch?v=mlz-K3tRVxQ)), I ended up studying New Delhi, Kolkata and Mumbai. 

<img width="1000" height="667" alt="A street in New Delhi, India." src="https://github.com/user-attachments/assets/7e2d3c03-687c-421b-a762-e3f50abd9a6f" />
_A street in New Delhi, India._

The first aspect that immediately popped out to me upon viewing the image was the extremely narrow streets; these streets can't be safe for many people to walk on solely because of the poor architecture and I wanted to achieve this feeling in my level. Another thing I wanted to achieve with the level is the very high numbers of electric wiring that can be seen; this isn't exactly a sustainable form of power infrastructure but definitely adds to the overall vibe of the level. Therefore I decided that the wires would be a feature of all phases of the level, and could theoretically even be swung off or turned into an environmental object that the player could ues, with enemies reacting to the consequent power outage.

The architecture and design of dense Indian cities with the other inspirations of Tomb Raider and City Escape, seemed like a sufficient base for a level design to build off of, so I started to construct a nodemap for the level with these ideas in mind. I decided that there would be three sections; the first section would incorporate the Sonic Adventure 2-type gameplay of running down a hill while being pursued; this idea would be logically extended by allowing the player to select one of two paths to follow, the high path and the low path; the high path would involve zipping through the buildings and would have more item rewards, but would be much harder to stay on and more dangerous - the low path would have many more low-end enemies and would be easier to stay on, but less rewarding so the player would have less equipment for the battles to come. The second part would be an exploration of alleys with several paths - one path being a single alley and another path being two converging alleys with slightly different rewards for each part, sort of like a Tomb Raider level but also inspired by the Brazilian _favela_ level, _Takedown_, in _Call of Duty: Modern Warfare 2_ (2009), where there is a fairly long close-quarters combat encounter with enemies inside an open-plan, but extremely constricted, impromptu set of slum streets. The third part would have involved a large city square that connected to a boss battle with an anti-corporate theme; it was going to allow the player to become more familiar with the environment that they would have found themselves in and would have used environmental storytelling to try and give them a reason for actually being this place, and would have led to a titanic confrontation with the enemy forces in the second level of the game.
  
<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/1f2da48b-d89f-4846-a277-25158987a2d8" />
_The level's nodemap_

# Playtesting
I missed the first playtest due to negligence, however I was present at the second playtest and did provide a level that nine people played and submitted feedback for. I was especially interested in feedback on the level that I had designed, as it seemed to be a very different concept to many of the other levels that had been proposed; I received a very mixed bag of reviews, partially due to how unpolished the level was - many complained that it was empty; the average rating that was given to the level's theme was a mediocre 5.89 (but with a very large standard deviation) and to the overall level itself a 6.11, lower than Assignment 1's ridiculous nuclear bomb themed level, due to the implementaqtion of the level being flawed. While the concept of the level was quite well liked, and it was agreed by most that there was a sufficient number of setpeciies within the level; almost everyone agreed that the ramp and downhill section of the level was the best. Therefore it was decided to emphasise this aspect of the level over the others.

<img width="539" height="426" alt="image" src="https://github.com/user-attachments/assets/54f76278-ca21-4d7f-9bc4-5309d1dfe325" />

_The feedback as to the best part of the level_

<img width="748" height="509" alt="image" src="https://github.com/user-attachments/assets/f2c0c9e7-858a-46ad-a6b8-e04c8c1e344a" />
_The rating of the overall level_

One specific problem that was solved involved the start of the level. The start of the level, which immediately throwing the player into a combat encounter, was far too difficult. It was solved by adding an additional platform that allows the player to obtain their bearings and by reducing the number of enemies that they would immediately have to fight, as well as moving some of the ammo pickups to the start of the level.

<img width="1157" height="542" alt="image" src="https://github.com/user-attachments/assets/80a57e90-2e96-4b52-a729-9220c3181f22" />
_Before the changes..._

<img width="998" height="531" alt="image" src="https://github.com/user-attachments/assets/75a9b6c4-a2fd-4890-abdf-9e60f7b64c82" />
_And after!_

<img width="763" height="519" alt="image" src="https://github.com/user-attachments/assets/78909e47-f145-4003-9c1c-fa3fcaf8c217" />
_Complaints about the level's difficulty_

# Summary
Originally the level was going to have three large sections. However, after the second playtest, although not really in response to any particular piece of feedabck, it was decided that the level was too long, empty and boring, so the third section was entirely removed (the boss room being moved to the end of the second section and the second section was shortened; only the "two streets" section remained and the part leading up to it was severely shortened. This provided a tighter experience and reduced the boredom that the player felt, as they were not spending several minutes doing nothing. Later on this was shortened even more to try and maximise the number of combat encounters, so the final map of the level (using the Unreal Engine "top" view) looked like this:

<img width="1174" height="545" alt="image" src="https://github.com/user-attachments/assets/2634a41d-eecf-4ae1-9c6f-19b4b8b4b530" />
_The top view of the level. Notice how long it is even after half of it was removed_

Overall I consider this to be a successful application of the design process.