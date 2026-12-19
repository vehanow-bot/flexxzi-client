FLEXXZI CLIENT — GOD KING EDITION
Creator: FLEXXZI
Minecraft Java: 1.21.11 | Fabric | Java 21

============================================================
១. អ្វីដែលមាននៅក្នុង Project
============================================================
- Source code របស់ Fabric Client Mod សម្រាប់ Minecraft 1.21.11។
- Module manager និងប៊ូតុង Enable/Disable។
- Theme system និង HUD Editor។
- Config JSON នៅក្នុងថត config របស់ Minecraft។
- HUD: FPS, Advanced FPS, Ping, Coordinates, CPS, Armor,
  Keystrokes, Direction, World Clock, Speed, Memory, Biome,
  Potion Effects, Target HUD និង Custom Crosshair។
- GUI key: RIGHT SHIFT
- HUD Editor key: RIGHT CONTROL

ចំណាំ៖ HTML Preview គឺជា Demo ដាច់ដោយឡែក។ Toggle និង Theme នៅក្នុង
HTML មិនបានកែប្រែ Minecraft ឬ Java Mod ទេ។

============================================================
២. តម្រូវការមុនដំឡើង
============================================================
- Minecraft Java Edition 1.21.11
- Fabric Loader ដែលសមស្របនឹង Minecraft 1.21.11
- Fabric API សម្រាប់ 1.21.11
- Java 21

============================================================
៣. របៀប Build Mod
============================================================
១) ដំឡើង Java Development Kit (JDK) 21។
២) ដំឡើង Gradle ឬបន្ថែម Gradle Wrapper ទៅក្នុង project។
៣) បើក Terminal/CMD នៅក្នុងថត versions/1.21.11
៤) ដំណើរការ command: gradle build
៥) ប្រសិនបើ Build ជោគជ័យ JAR នឹងស្ថិតនៅក្នុង build/libs/

Windows PowerShell:
   gradle.bat build

============================================================
៤. របៀបដំឡើង Mod ក្នុង Minecraft
============================================================
១) ដំឡើង Fabric Loader 1.21.11។
២) ដំឡើង Fabric API 1.21.11។
៣) ចម្លង JAR ដែលបាន Build ទៅក្នុងថត .minecraft/mods
៤) បើក Minecraft ដោយប្រើ Fabric profile។
៥) ចុច RIGHT SHIFT ដើម្បីបើក FLEXXZI GUI។
៦) ចុច RIGHT CONTROL ដើម្បីបើក HUD Editor។
៧) អូស HUD element ដើម្បីផ្លាស់ទី ហើយចុច Save Layout។

============================================================
៥. របៀបកំណត់ Module
============================================================
- ក្នុង GUI ចុច module ដើម្បីបើក/បិទ។
- ចុច THEMES ដើម្បីជ្រើស Theme។
- ចុច SAVE ដើម្បីរក្សាទុក Configuration។
- ចុច LOAD ដើម្បីផ្ទុក Configuration។
- Config file:
  .minecraft/config/flexxzi_client_ultra.json

============================================================
៦. ស្ថានភាពមុខងារ និងការធ្វើតេស្ត
============================================================
- ZIP ដើមមិនមាន Gradle Wrapper។
- Environment នេះមាន Java 21 ប៉ុន្តែមិនមាន Gradle។
- ការទាញយក Gradle ពី Internet មិនអាចធ្វើបានក្នុង environment នេះ។
- ដូច្នេះមិនអាចបញ្ជាក់ថា Source Compile បាន ឬបង្កើត JAR បានទេ។
- មិនមាន Minecraft Client runtime ដើម្បីសាកល្បង GUI/HUD ក្នុងហ្គេម។
- NameTag System ពេញលេញ, Zoom, Toggle Sneak, Mouse Tweaks,
  hit animation និងការរាប់ Totem Pop ដោយស្វ័យប្រវត្តិ មិនទាន់បាន
  បញ្ចប់ ឬផ្ទៀងផ្ទាត់។
- Toggle Sprint និងមុខងារ PvP មួយចំនួននៅតែត្រូវការការកែលម្អ។
- កុំចាត់ទុកមុខងារដែលមិនបានសាកល្បងថាដំណើរការពេញលេញ។

បើ Build មាន error សូមរក្សាទុក error log ទាំងមូល ដើម្បីកែតម្រូវ
តាម Minecraft 1.21.11 mappings និង Fabric API ដែលបានប្រើ។

FLEXXZI CLIENT — GOD KING EDITION
CREATED BY FLEXXZI

============================================================
៧. Build ងាយៗលើ Windows
============================================================
១) ដំឡើង JDK 21 និង Gradle (Gradle 8.14 ឬ version ដែល Fabric Loom 1.14 គាំទ្រ)។
២) បន្ថែម Java និង Gradle ទៅក្នុង PATH របស់ Windows។
៣) Double-click BUILD_WINDOWS.bat នៅក្នុងថត Project នេះ។
៤) រង់ចាំ Gradle ទាញយក Minecraft/Fabric dependencies និង Build។
៥) JAR នឹងស្ថិតនៅ៖
   versions\1.21.11\build\libs\

បើ Build បរាជ័យ សូមថត/ចម្លង error ទាំងមូល។ កុំប្តូរ Minecraft version
ឬ mappings ដោយចៃដន្យ ព្រោះវាអាចបង្កើត API incompatibility។

============================================================
៨. ចំណាំសំខាន់
============================================================
Project នេះជាប្រភព Java Fabric Client Mod ពិត មិនមែន HTML client ទេ។
ប៉ុន្តែ ZIP នេះមិនទាន់មាន JAR ដែលបាន Compile ហើយមិនទាន់បានសាកល្បងក្នុងហ្គេម។
មុខងារ Zoom និង Toggle Sneak មាន class placeholder ប៉ុណ្ណោះ ហើយមិនទាន់បាន
ភ្ជាប់ទៅ Module Manager។ Mouse Tweaks ក៏ជាសេចក្តីពិពណ៌នា/placeholder។
Totem Pop Counter មិនទាន់មាន event detector សម្រាប់រាប់ pop ដោយស្វ័យប្រវត្តិ។
សូមកុំចាត់ទុកវាជា release-ready រហូតដល់ Build និងសាកល្បងក្នុង Minecraft។
