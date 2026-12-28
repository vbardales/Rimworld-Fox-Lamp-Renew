---
localization: complete
translation_en: complete
translation_fr: complete
mod:          Fox Lamp Renew (unofficial)
packageId:    nelim.foxlamprenew
repo:         Rimworld-Fox-Lamp-Renew
remote:       https://github.com/vbardales/Rimworld-Fox-Lamp-Renew.git
visibility:   public
detached:     yes
licence:      silent
licence_at:   neither the 1.5 mod folder nor its Workshop page says anything
upstream_mod_remotes: N/A
dependencies: verified 2026-11-19 at f7641ee (About.xml: modDependencies Mlie.AFSydailyFox, Workshop 3540588386, loadAfter same, incompatibleWith mg.ferianstory.foxlamp; no OptionalCompat.xml, no patch file, no DLC)
workshop_required_items: done, 2026-11-20 (Virginie: Mlie.AFSydailyFox 3540588386 added as Required item on the Steam page, "fait" in chat)
showcase:     complete
tested_on:    2026-10-02 (English 2026-09-28 and 2026-09-29, French 2026-09-28 and 2026-10-02, incompatibility pass 2026-09-29)
workshop:     3806767650 (0.1.0 prepublication, private item, not tested or reviewed)
workflow_stage: dormant[1.0.0]
remaining:
  - 1.0.0 is published, public, watched and thanked; non-regression green on 2026-12-28: English 14/14, French 06 and 07 2/2, incompatible fork 2/2 (Tests/Pickle/Evidence/noreg-*). Older notes: git log of this file.
  - 1.7 watch: the dependency page 3540588386 says it was re-released for RimWorld 1.7 as a new item 3841646678 and gets no more updates; at the 1.7 pass change the dependency id and the Steam Required item.
  - unverified: the upgrade case (TESTING.md 13.4, a save made before the light existed): no step can make that save. Not
    applicable to the gate, residual risk.
session:      local_4d5ec83f-1052-4291-bf9a-7d4baa33373e
updated:      2026-12-28 replays 14.a..14.j and 14.c..14.e: stage dormant[1.0.0], owner yes relayed by Luciole; nothing to remove from the WSL cache. Before: 2026-11-20 replay startWatch.. typed by Virginie (ledger FoxLampRenew-20261120-startWatch-end.tsv): 14.b, 14.d, 14.f to 14.i done, stage runNoRegression[1.0.0], first open 14.a (rerun of the suite on the published build). Earlier states: git log of STATUS.md.
settings_audit: not_applicable
ecosystem_line: 1.0
thanks_drafted_line: 1.0
audit_revision: 05bddb172279da82563ed9e3116b42d8512f0ea8
audit_result: passed_through_writeTests
code_review_sha: 63dea6efaa32b7ca131f8c1ec12644c24c9c0063
publication_changelog_review_sha: 63dea6efaa32b7ca131f8c1ec12644c24c9c0063
echo_review_sha: 16f5f503d48a5e07dec6a57f0c773325808e6c6f
social_preview_sha256: e27fc5598cf67460a1f869a5a896525b69ccbf12148e3f1027a73434d99f115d
preview_source_decision: redo, 2026-11-19
protocols_read_sha: 147431fa3da44f45d56a9125c9b3519fff7a3e88
---
# Fox Lamp Renew (unofficial): current state

## NSB (sync 2026-11-19)

Rules of the owner (2026-11-05) applied: NSB places, colonists, animals free; colonist or domestic animal outside NSB needs express validation; colonist properties change only with express validation; every outfit free; every included animal in the gallery (rule 5, 2026-11-06).
NSB since last sync (2026-11-13), read 2026-11-19 (stage `writeReleaseDocs`: noted only, no shotlist or scenario written): 10 commits listed, 2026-11-16 to 2026-11-19. Files touched: `VALIDE.md`, `VTW-BODYTYPES.md`, `TESTING.md`, `NEUTRES-TETE.md`, `IORI-PROFIL.md`, `CELESTE-PROFIL.md`, `MIEL-PROFIL.md`, `GALERIE.md` (a seed path note), `ACG-FAISABILITE.md`, run journals moved to `runs/pickle.md`, new plan `RECONSTRUCTION-SAUVEGARDE.md` (2026-11-18, nothing built). Not touched: `NSB-ROSTER.md`, `APPARENCES-CANON.md`, `CATALOGUE-ANIMAUX.md`, the three place docs, the Nelim and Shogun profiles. `VALIDE.md` diffs read for Nelim, Shogun, calm-zone: Nelim appearance validated as the mod uses it (`Roo_HD_Hair_Highpony`, `Roo_Royal_LongHD` under headgear, tattoos `Face_Love` and `Body_Heart`), "Nelim et Jiro: plus rien"; no change to Shogun. The reconstruction plan (`Nelims-tribe-v2`) keeps every named place with the same name and centre, `calm-zone` included: shotlist unchanged, to re-check when v2 lands (the save pawn `LabradorRetriever59410` goes with the old save, the scenario spawns Shogun by name). NPT since 2026-11-13: two catalogue commits on `face-parts.md` (vanilla Core heads have no mouth, Facial Animation draws it): no step and no entry the shotlist uses; no commit of `docs/steps.md`. Nothing for this mod to update; no colonist property, outside-NSB pawn or included animal changed. Previous sync (2026-11-13, kept): NSB since 2026-11-09: one commit only (18abf53, 2026-11-12), the folder `docs/` spelled `Docs/` (pure rename, 0 line changed): `calm-zone`, Nelim, Shogun profiles, animals catalogue, roster, appearances untouched. NPT since (2026-11-09), diffs read: `PickleTools/docs/steps.md` was moved out by the 2026-11-12 index commit (the steps catalogue is now `docs/steps.md` of the protocols root). New steps that serve this mod: `Nelim's Pickle Tools: the decor {string} at ({int}, {int}) burns` (fills fuel and switches on a placed fuel-burning thing, reads no glow back; a possible way to light the lamp for scene 2), `the main bar, the speed controls and the mouse-over readout are hidden` (ScreenshotStudio, scene 4 inspect pane), BillAutopilot `the cell ({int}, {int}) is lit at least {int} percent` (assert a real light pool before the capture, line 655 of `docs/steps.md`). Nothing renamed or removed that `09-gallery.feature` calls; the Fox Lamp steps (lines 1344 to 1350) unchanged. Scenes 3 and 4 left as accepted by Virginie. No colonist property or outside-NSB pawn change.
Places read: 2026-11-19 (`git log` of NSB docs since 2026-11-13: no place doc touched, `calm-zone` kept by the v2 plan). Tribe read: 2026-11-19 (commit list and `VALIDE.md` diffs for Nelim and Shogun; no profile opened, per-pawn dates below unchanged). Steps read: 2026-11-19 (`git log` of `steps.md` and catalogues since 2026-11-13, diffs of ace6816b and 287e7293).

| Place | Shots | Changes for the gallery | Last read |
|---|---|---|---|
| `calm-zone` (cream square, centre (200, 187)) | 1 to 4 | decor inside the square (4 plants, hay, stool, Beer), all removed after the capture; hour and weather per scene | 2026-11-07 |

| Colonist | Shots | Outfit per shot | Last read | Exceptions |
|---|---|---|---|---|
| Nelim | 1, 2, 3 | rust shirt, olive trousers all day (story: keeper in work clothes, not the validated tunic); flophat at noon (sun), hat off at dusk, teal cape at night (cold, 12 degrees) | 2026-11-07 | none since 2026-11-07: Virginie chose canon ("canon, vu que pas de raison"): scenes 2 and 3 `Roo_HD_Hair_Highpony`, scene 1 under the hat `Roo_Royal_LongHD`, tattoos kept (header fixed); lids are scene expression, free; scenes 2 and 3 to replay |

| Animal | Shots | Outfit | Last read | Exceptions |
|---|---|---|---|---|
| Shogun | 1 to 4 | none (collar daily validated; bare validated; story has none, scene 4 asleep) | 2026-11-07 | spawned as a new `LabradorRetriever` named "Shogun" after the save's animals are removed, not the save pawn `LabradorRetriever59410` (coat (220,198,160), collar): same name, in NSB: none to ask, note only |

| Included animal (rule 5) | Shots |
|---|---|
| none: the mod adds a lamp, no animal | n/a |

## Ecosystem (PiI, 2026-11-13, study `docs/inventory/ecosystem-steam/FoxLampRenew.md`, protocols 3975801)

Only the original Fox Lamp 2166575832 (RimWorld 1.2, dead) and Fox Lamp Forked 3248294052 (1.5, dead for 1.6, one shared defName `Fox_Lamp`) hold `Fox_Lamp`. No 1.6 competitor. Dependency SydailyFox (Continued) 3540588386 is alive on 1.6 (its original 2134320184 is dead, 1.2). PiI subscribed to nothing.

Comparison (PiI, 2026-11-13): the 1.2 original 2166575832 holds nothing more than the 1.5 fork: every Defs file, `Patches/Flickable.xml` and all textures are byte-identical to the fork (`1.5/Defs`); only `About/Preview.png` differs. Nothing exclusive to the original. Not carried by this mod, on purpose (see ATTRIBUTION.md): the other four lamps, `AF_CITE`, `AF_SpecialBuildingBase`, `Flickable.xml`, the 26 Languages folders. Original unsubscribed by PiI.

Links block (PiI, 2026-11-19, protocols 0ef2ef1): parents 2166575832 (1.2), 3248294052 (1.5), 3540588386 (1.6, our dependency); linked 2134320184 (SydailyFox 1.2), 2817403346 (Legacy SydailyFox Continued), 2816826107 (Miho, the celestial fox, 1.6). No patch, retexture or translation found. Full block in `docs/inventory/ecosystem-steam/FoxLampRenew.md`.

## Settings audit (5.g, redone 2026-11-19 at df6086c)

Result: `settings_audit: not_applicable`. Inventory read now: one ThingDef (`Mod/Defs/Fox_Lamp.xml`), two textures, a French DefInjected file, no `Source/`, no assembly, no `MainButtonDef`, no ModSettings class, no patch, no `LoadFolders.xml` (grep `MainButtonDef|ModSettings` in the Def: 0). Fuel, refuelling and the on/off switch belong to the game's per-building comps (`CompRefuelable`, `CompFlickable`, `CompGlower`). Beauty, work cost, fuel capacity and light radius are authored constants with no player need to expose them. So no useful settings page is missing, and no empty page or MainButtons shortcut ships. Persistence, input, RIMMSQOL tests: not applicable. In-game behaviour is covered by `TESTING.md` and the Pickle suite, not by this audit.

## Translation audit (6.h, redone 2026-11-19 at df6086c)

Inventory: two texts, `Fox_Lamp.label` and `Fox_Lamp.description`. English lives in the ThingDef; French in `Mod/Languages/French/DefInjected/ThingDef/Fox_Lamp.xml` (both entries non-empty). French label is "Lampe Fox" since 2026-11-13 (Virginie; "Fox" stays, "Lamp" becomes "Lampe"; `Docs/review-names.md`). `Check-Translations.ps1` PASS 2026-11-19 (2 source texts, French injections, formatting tokens). French review by Virginie: 2026-10-11 (see Workflow audit above), the label change is hers. `TRANSLATION_REVIEW.md` generated. In game, French label shown: `unverified` until scenario 06 replays (see remaining).
