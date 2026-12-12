---
icon: history
order: 70
---

# Changelog

## Version 1.3.2
<p style="font-size:0.75rem; font-weight:400; opacity:0.38; letter-spacing:0.02em; margin:-0.85rem 0 1.2rem;">13 December 2026</p>

* **Fixed:** on Houdini 22.0.530, legs no longer rest twisted in IK, and IK and FK match at rest.
* **Fixed:** switching a leg from FK to IK no longer shifts the knee on knock-kneed and bow-legged characters.
* **Fixed:** lifting an IK foot forward on a clip no longer flips the leg.
* **Fixed:** an arm that is straight in the clip no longer twists when its IK hand is moved.
* Existing rigs: delete the rig node and press **Build Character** to pick these up.

## Version 1.3.1
<p style="font-size:0.75rem; font-weight:400; opacity:0.38; letter-spacing:0.02em; margin:-0.85rem 0 1.2rem;">12 December 2026</p>

* **Fixed:** on knock-kneed or bow-legged characters, lifting an IK foot no longer swings the knee sideways.
* **Fixed:** legs that rest almost straight keep their thigh length when the knee bends in IK.
* Existing rigs: delete the rig node and press **Build Character** to pick both up.

## Version 1.3
<p style="font-size:0.75rem; font-weight:400; opacity:0.38; letter-spacing:0.02em; margin:-0.85rem 0 1.2rem;">25 November 2026</p>

* New: **Boxlayout Size** in Rig Settings resizes the face board.
* New: each **Bake Look At Target** layer can carry its own **Layer Settings**.
* New: skin uses Character Creator's micro normal, cavity, specular mask and SSS maps, with **Micro Detail** and **Cavity** controls.
* New: props added to the rig's APEX scene render with the character.
* **Fixed:** bent knees in IK no longer stretch the thigh.
* **Fixed:** on Houdini 22.0.508, the face bones and hair roots no longer drift off the head.
* Bug fixes and improvements.

## Version 1.2
<p style="font-size:0.75rem; font-weight:400; opacity:0.38; letter-spacing:0.02em; margin:-0.85rem 0 1.2rem;">25 October 2026</p>

* New: **Shoulders** on Auto Breathe turns the breathing's shoulder lift off.
* **Preroll** for Face Puppet and Face Key Muscle recording now defaults to 3 seconds.
* **Fixed:** some hand poses turned a finger a full circle between two keyed poses.
* **Fixed:** a Face Puppet or Face Key Muscle take could stop as soon as it started.
* **Fixed:** opening **Recording Settings** shrank the Face Key Muscle drawing.

## Version 1.1
<p style="font-size:0.75rem; font-weight:400; opacity:0.38; letter-spacing:0.02em; margin:-0.85rem 0 1.2rem;">21 October 2026</p>

* New: **Look At Target** looks at a camera or any object, from the rig node's **Auto Animation** folder.
* New: the Look At target follows a camera animated in the animate state, through Houdini's constraints.
* **Fixed:** the rig node's tools picked the wrong rig once an animate-state constraint existed.

## Version 1.0.1
<p style="font-size:0.75rem; font-weight:400; opacity:0.38; letter-spacing:0.02em; margin:-0.85rem 0 1.2rem;">20 October 2026</p>

* New: **slidersFollowClip** on the Face gear moves the sliders on the face with the clip.
* **Fixed:** two-shape face sliders drove their first shape at double strength.
* **Fixed:** the APEX Rig's type properties named a development build.

## Version 1.0
<p style="font-size:0.75rem; font-weight:400; opacity:0.38; letter-spacing:0.02em; margin:-0.85rem 0 1.2rem;">12 October 2026</p>

The first release.

**Import and look development**

* Character Creator 5 and iClone 8 characters, FBX or USD, with Karma XPU MaterialX materials and the lookdev controller.

**Rig**

* New: APEX control rig, built by **Build Character**.
* New: facial rig with every morph channel keyable, on-face sliders and a face board.
* New: **Character Picker** pages for body, hands, feet and face.

**Animation**

* New: **Face Puppet** recording with Character Creator's puppet profiles and Full Face presets.
* New: **Face Key Muscle** posing on any layer, with Ease In / Ease Out and recording over time.
* New: 301 expression presets and 71 hand poses in the Animation Catalog.
* New: **Auto Blink** and **Auto Breathe**.
* New: **Look At** with gaze-driven eye morphs.
* New: motion clips with **Play Clip**, and layer tools including **Revert to Clip**.
* New: **Stash Rig** for fast reopening of saved scenes.

---

!!!info
Future updates and their changes will be listed here. **All future updates to this product are included with your purchase.**
!!!
