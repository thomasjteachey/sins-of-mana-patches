# Sin of Mana add-on patches

Unofficial IPS add-ons for **Sin of Mana 2.060**, Praetarius5018's Seiken Densetsu 3 mod.

**[Download all 12 add-ons as a ZIP](https://github.com/thomasjteachey/sins-of-mana-patches/releases/latest).**

## Installation

Use an IPS patcher on your own unheadered Japanese ROM. Start with the [original Sin of Mana 2.060 release](https://ngplus.net/mods/sin-of-mana/releases/2-060/): `Seiken Densetsu 3 (Japan).sfc` (unheadered, MD5
`58ebd7cbf28ceadc03aec4f448956a0b`) + `Seiken Densetsu 3 (J)_sinofmana_2060.ips`, which
gives a 6 MB ExHiROM file (MD5 `1f111cc4630ec2e39c6851b6548dba27`). They also work on top
of the mod's Normal difficulty and bonus fight patches.

Back up the patched ROM, then apply the add-ons you want. Apply
`sinofmana_equip_descriptions.ips` if you use `sinofmana_shop_descriptions.ips`.
You can apply the selected add-ons in any order.

## The patches

| Patch | What it does |
|---|---|
| [sinofmana_equip_descriptions.ips](patches/sinofmana_equip_descriptions.ips) | The EQUIP screen's help box describes the highlighted weapon or armor (stats and special effects), and updates when the slot cursor moves. Also fixes garbage room tiles that could show after leaving the equip screen. |
| [no_popup_messages_fixed.ips](patches/no_popup_messages_fixed.ips) | Hides the stat-change popups ("Attack up", ...) and status ailment messages. Fixed version of `misc_patches/no_popup_messages.ips`, which also stopped stat buffs (Power Up, Protect Up, Life Booster, Magic Shield, ...) from doing anything. Also repairs a ROM that already has the old patch. |
| [sinofmana_fast_menus.ips](patches/sinofmana_fast_menus.ips) | Faster main menu and screen transitions: shorter fades, no long pause on black, faster graphics and text loading, faster submenu slides. Same screens, same result. |
| [sinofmana_revenge_bar.ips](patches/sinofmana_revenge_bar.ips) | A bar under each enemy showing how close it is to its revenge (counter) attack. |
| [sinofmana_enemy_buff_markers.ips](patches/sinofmana_enemy_buff_markers.ips) | Up / down arrows beside the enemy's bar for raised or lowered stats. |
| [sinofmana_party_cast_bar.ips](patches/sinofmana_party_cast_bar.ips) | A bar under a party member while they cast, filling as the spell gets ready. |
| [sinofmana_enemy_cast_bar.ips](patches/sinofmana_enemy_cast_bar.ips) | The same for enemies. |
| [sinofmana_party_buff_icons.ips](patches/sinofmana_party_buff_icons.ips) | Buff / debuff icons beside each party member's HUD. |
| [sinofmana_levelup_info.ips](patches/sinofmana_levelup_info.ips) | At the level-up stat choice, a panel shows what the highlighted stat does, the next spell it unlocks in the current class, and the character's Lv60 capstone for it. |
| [sinofmana_shop_descriptions.ips](patches/sinofmana_shop_descriptions.ips) | The equipment descriptions in a shop's buy / sell ring, in the same top panel. |
| [sinofmana_enemy_weaknesses.ips](patches/sinofmana_enemy_weaknesses.ips) | While you pick a target, the lines under the target bar list the enemy's weak and resisted elements (weak / drain / repel / void / half), read from the game's own data for that enemy, bosses included. |
| [sinofmana_spell_details.ips](patches/sinofmana_spell_details.ips) | While the ring menu shows a spell, the lines under its bar show its element and cast time (from the game's data), what it does and its possible upgrades (from the mod's spell sheet). |

The nine bar / panel patches share one engine: each carries all of it plus its own
on/off switch, so they never conflict with each other.

## Credits

Made by ttopper, written with Claude (Anthropic's AI assistant). Sin of Mana by Praetarius5018.
