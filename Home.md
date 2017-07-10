Welcome to the elements wiki!
## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The goal of the game is to balance the elements, according to the rules of elemental interactions.  There are five elements - wood, fire, earth, metal, and water - represented by five colors - wood(green), fire(red), earth(yellow), metal(white), and water(blue).

#### Gameplay Mechanics
The player is trying to balance the elements.  The elements each begin with a randomly generated numeric value.  Each element is able to grow or subtract 1 from its value by combining with another certain element. The rules for these interactions are:

Supporting interactions:
* wood & fire = Fire + 1
* fire & earth = earth + 1
* earth & metal = metal + 1
* metal & water = water + 1
* water & wood = wood + 1

Damaging interactions:
* wood & earth = earth - 1
* fire & metal = metal - 1
* earth & water = water - 1
* metal & wood = wood - 1
* water & fire = fire - 1

#### Level Design
a typical puzzle will have the values of the elements skewed at the start, and the player's goal will be to bring the elements back into balance.

[Back to top ^](#)

---

### Technical

#### Scenes
* an opening scene that lists the interactions and tells the players that their goal is to use these rules of interaction to bring the elements back into balance
* the game scene where the player is able to drag the elements in order to combine them

#### Controls/Input
dragging one element onto another to combine them and generate the new values as a result of that interaction

#### Classes/SKS
* Classes
  * the elements
* SKS
  * gameScene.sks
* rulesExplanation.sks


[Back to top ^](#)

---

### MVP Milestones


#### Week 1
_planing your game_

by end of week - have built version 1

* day 1 - build a perfect pentagon
* day 2 - build a simple version with just two elements, and the user is able to drag one onto the other
** user touch, circle's position is location of touch - (only requires touches_began and touches_moved)add value changes and also that the elements reset to their initial position after dragging
* day 3 - add a third element, and implement the logic of different elemental interactions
* day 4 - add the remaining 3 elements and make sure that the user is able to drag all of them onto all of the other, and have the values change according
* day 5 - debug and brainstorm for next version


#### Week 2
_finishing a playable build_
* playtest version 1 
* add a second set of consequences for elemental combinations
* challenge mode by end of week

#### Week 3
* [goals for the week]
* focus on art this week 
* add textures for each of the elementals 
* find graphical representations for each elements
* implement textures - put pictures of elements on top of circles of corresponding colors
* user testing

#### Week 4
_starting the polish_
* [goals for the week, should be finishing all core gameplay]
* changes based on user testing
* more user testing
* apple developer account
* submit to app store

#### Week 5

_submitting to the App Store_
* read initial feedback on app store
* plan marketing strategy/pitch/elevator speech

[Back to top ^](#)