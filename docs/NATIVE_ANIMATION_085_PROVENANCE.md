# Native Animation cumulative 0.8.5 source provenance

## Current user-approved cumulative integration — Dec 5, 2026 (52c2a8f)

Authoritative working source:
`52c2a8f1774bad3d47175e5c2126ff27768a8615`
https://github.com/tyronmiller55-spec/SpidyVR/commit/52c2a8f1774bad3d47175e5c2126ff27768a8615

Branch `feat/088-na-polish`: 0.8.8-na-beta4.5, the testers' CURRENT. Official Spidy
0.8.8 (`cf0b279`) plus Native Animation Beta 4, the beta4a/4b polish (point-jump
teleport, late/heavy landings, beam telemetry, handstand landing touch, looser
catch, kicks that finish), and the features ported from 0.8.7-na-beta3y–aa
(Turn off ASW at Quest Link launch, side flips on a held A, pin feet at a
switch). Settings revision 35. The version label is `0.8.8-na-beta4.5`:
`parseVersion` stops at the hyphen, so this compares as official 0.8.8 and the
Update button will not offer 0.8.8 over it. A later official Spidy (0.8.9 or
newer) would still show as an update.

The owner played the ported build, said "Yep, I tried it it feels good," and
asked to update Native Animation CURRENT to beta 4.5 on the 0.8.8 rebase (`t79u`).

Publication starts from live NativeAnimation main
`0d0719d` (after PR #9), preserving history.
The owner explicitly authorized this CURRENT release.

Exact tree parity policy (same as before, verified with Git blob IDs and modes):
- All tracked files other than the two below match the working source exactly.
- `README.md` is publication-specific documentation.
- This provenance document is additional publication-only documentation.
- `.github/workflows/release.yml` remains deliberately omitted. No workflow, rule
  change or automatic publication is added.

Windows build of `52c2a8f`: the Release workflow on `feat/088-na-polish` with
`publish=false`. The run URL, SHA-256 and byte size of the CI zip
`Spidy-0.8.8-na-beta4.5-win64-52c2a8f.zip` (unpacks to
`Spidy-0.8.8-player-torso-52c2a8f`) are recorded in the ✅ CURRENT release notes.
The local zip of the same tree has no bHaptics key; the CI zip is the player
asset.

Off of revisions 30–32 plays as beta4a; off of 33–35 plays as beta4b. Off of
UNIFIED HANDOFF still equals beta3r (except a web already out never predicts a
landing mid-swing). A 0.8.7-na-beta3aa ini that already wrote the later keys
keeps that choice.

## Earlier integration — Nov 29, 2026 (4155d10)

Authoritative working source:
`4155d1019f9e7d4350a76daae4f4929bc3cf9045`
https://github.com/tyronmiller55-spec/SpidyVR/commit/4155d1019f9e7d4350a76daae4f4929bc3cf9045

Branch `feat/088-na-beta4`: 0.8.8-na-beta4, the testers' CURRENT. Official Spidy
0.8.8 (`cf0b279`, first-time VR setup and the comfort vignette) plus the Native
Animation line through beta3x. The owner played beta3x on Nov 29, 2026, said
"That's it. You did it. That's CURRENT, let's rebase to 0.8.8" and asked for
Native Animation Beta 4 as CURRENT (`t76u`). The session was about 13 locked-in
minutes on Quest Link 1.210 with ASW off (stamp `game-vr-20261129-123301`,
build line `0.8.7-na-beta3x (commit 2389c771d0)`), median 72 fps, a normal
quit, no crash.

Beta 4 since the previous CURRENT (`b426479`, 0.8.7-na-beta3p): official 0.8.8;
unified handoff (the incoming body is posed to the headset, the swap is one
frame, momentum on the next, release within a few frames); the body stays with
the headset; mid-air view fights, a landing hold that never ended, and early
predicted landings are fixed; physics webs no longer fight a taut line, and
the hanging-line pull eases out; an advice-only ASW tip on Meta's runtime.
Settings revision stays 29. Off of UNIFIED HANDOFF still equals beta3r
(except a web already out no longer predicts a landing mid-swing). Showtime's
vignette and official 0.8.8's comfort vignette are two fields. Everything from
beta3p is still in.

Publication starts from live NativeAnimation main
`402506c3ae5b497f38fc766794b47f2810f6e8a7` (after PR #8), preserving history.
The owner explicitly authorized this CURRENT release.

Exact tree parity policy (same as before, verified with Git blob IDs and modes):
- All tracked files other than the two below match the working source exactly.
- `README.md` is publication-specific documentation.
- This provenance document is additional publication-only documentation.
- `.github/workflows/release.yml` remains deliberately omitted. No workflow, rule
  change or automatic publication is added.

Windows build of `4155d10` (CI CTest and Python protocol tests passed):
https://github.com/tyronmiller55-spec/SpidyVR/actions/runs/46312893113
Release asset `Spidy-0.8.8-na-beta4-win64-4155d10.zip` (unpacks to
`Spidy-0.8.8-player-torso-4155d10`), SHA256
`fd13031acb548ff55ee7195ecdb4478f881697cebddb518277c7f71835bbafc6`,
19,168,019 bytes.

Known limits going into this CURRENT (see the README): leftover oddness on
point jumps, walking on beams, and high-speed or heavy landings; kicks and
handstands still need work; the wall pieces are on SpidyVR's own walls only;
LEVEL does not roll the view on dodges; the game's 0xC0000409 in long sessions.

## Earlier integration — Nov 26, 2026 (b426479)

Authoritative working source:
`b4264797406743020969c19bdc7ddb42f2e2b475`
https://github.com/tyronmiller55-spec/SpidyVR/commit/b4264797406743020969c19bdc7ddb42f2e2b475

Branch `feat/087-next`: 0.8.7-na-beta3p, the testers' CURRENT. The owner played
beta3p on Nov 26, 2026, said "Ok, this is fine" and asked for it to become the
CURRENT release (`t153u`), then approved publishing it here. Earlier that day he
confirmed beta3m's crash fix ("No MDMP, game ran fine").

Beta3 since the previous CURRENT (`1418992`): the VR thread's 16 MB stack for
the 0xC00000FD crash (beta3m) and the GPU bridge start order (beta3j to beta3l);
HEAD LEVEL as the default with LEVEL KEEPS HIM WITH YOU and the smoothing clock
fix (beta3p); wall run push, wall fling any way, sticky palms, grip-held
handstands, the thick swing line removed (beta3n); the wall slide pose, grip
locks the wall jump, the held line in the fist and the rope grip (beta3o); web
rope physics, reel out and air physics on a swing, point jump off wall grabs,
grip to stick, Showtime auto kinds, double-tap A, kick lunge, feel, chamber,
lean and target ring (beta3b to beta3i); Crime Run (off by default). Settings
migrations 17 to 27 turn the new features on once; a saved off stays off, and
revision 27 turns a saved HEAD FULL into LEVEL once.

Publication starts from live NativeAnimation main
`53ebc5aeaf9990471a76de41dcb859c59a4eb992` (after PR #7), preserving history.
The owner explicitly authorized this CURRENT release.

Exact tree parity policy (same as before, verified with Git blob IDs and modes):
- All tracked files other than the two below match the working source exactly.
- `README.md` is publication-specific documentation.
- This provenance document is additional publication-only documentation.
- `.github/workflows/release.yml` remains deliberately omitted. No workflow, rule
  change or automatic publication is added.

Windows build of `b426479` (CI CTest and Python protocol tests passed; core
tests 995/997 locally under Wine, the two misses Wine-only target-scan checks):
https://github.com/tyronmiller55-spec/SpidyVR/actions/runs/45896082078
Release asset `Spidy-0.8.7-na-beta3p-win64-b426479.zip` (unpacks to
`Spidy-0.8.7-player-torso-b426479`), SHA256
`3e725db0fd5f5161f5ea50087dd23c193c6c874c90afcd16326add37a471221f`,
18,640,598 bytes.

Known limits going into this CURRENT (see the README): kicks rarely land in the
logs so far; the wall pieces are on SpidyVR's own walls only; LEVEL does not
roll the view on dodges; the game's 0xC0000409 in long sessions.

## Earlier integration — Nov 21, 2026 (1418992)

Authoritative working source:
`1418992a8fda6a2f6044c75abafb52940814000e`
https://github.com/tyronmiller55-spec/SpidyVR/commit/1418992a8fda6a2f6044c75abafb52940814000e

Branch `feat/087-beta2`: 0.8.7-na-beta2, the testers' CURRENT. The owner played
beta2 on Nov 21, 2026, in a session of about 41 minutes from 8:09 AM PT (stamp
`game-vr-20261121-080924`, build line `0.8.7-na-beta2 (commit d48249762e)`),
said "it feels good, the polish is there" and asked for beta2 to become the
CURRENT release immediately (`t86u`). The branch tip adds to `d482497` the
full-length swing lines (`ab3c566`, looks only, a toggle), their docs
(`05718dd`), the shooter check log line (`4748216`), the forearm trust fix
(`afe6a39`, core-tested against the Nov 20 session) and the CURRENT docs
(`1418992`).

Beta2 since the previous CURRENT (`9e8d7cb`): point jump sounds, Y+B finishers
kept the game's, air dodge on B, Showtime ray fan, sticky handstands, wrist
shooters LOCKED TO ARM fixed (palm side and trust across wrist bends), and
full-length swing lines. Settings migrations 15 and 16 turn the new features on
once; a saved off stays off.

Publication starts from live NativeAnimation main
`fa7dd4f011572d27ab2694c5f4e54b2902931531` (after PR #6), preserving history.
The owner explicitly authorized this CURRENT release.

Exact tree parity policy (same as before, verified with Git blob IDs and modes):
- All tracked files other than the two below match the working source exactly.
- `README.md` is publication-specific documentation.
- This provenance document is additional publication-only documentation.
- `.github/workflows/release.yml` remains deliberately omitted. No workflow, rule
  change or automatic publication is added.
- The existing `test logs` directory is unchanged from main and matches
  `1418992`.

Windows build of `1418992` (core tests 964/964 locally; CI CTest and Python
protocol tests):
https://github.com/tyronmiller55-spec/SpidyVR/actions/runs/44929126698
Release asset `Spidy-0.8.7-na-beta2-win64-1418992.zip` (unpacks to
`Spidy-0.8.7-player-torso-1418992`), SHA256
`20acec3fc47fe9aa172730015c88a23f846ef6ae431a2efd01bdb38d88abb4cd`,
18,542,403 bytes.

Known limits going into this CURRENT (see the README): wrist shooters not yet
perfectly aligned; the head can briefly part from the neck during some
handoffs; handstands rarely catch; the game's 0xC0000409 in long sessions.

## Earlier integration — Nov 19, 2026 (9e8d7cb)

Authoritative working source:
`9e8d7cb50b39fbc6903ff5071e9f07dd9ddc9fea`
https://github.com/tyronmiller55-spec/SpidyVR/commit/9e8d7cb50b39fbc6903ff5071e9f07dd9ddc9fea

Branch `feat/087-beta1`: 0.8.7-na-beta1, the testers' CURRENT. The owner played
`81fc830` on Nov 19, 2026, in a session of about 26 minutes from 1:09 PM PT
(stamp `game-vr-20261119-130907`, Quest 3S, Meta Quest Link) and reported the
game had never felt better, Showtime working, and handoffs solid. He asked for
this to become CURRENT (`t78u`). Three follow-up commits on the same branch
turn the session's features on by default (revision 14), add NA Help testing
pages, and update the docs: `99082d8`, `8609464`, `9e8d7cb`.

The stack is Ilya's SpidyVR 0.8.7 plus the Native Animation work since the
previous CURRENT (`46195f7`): headset-first view, air takeover and landing
blend, NA · tabs and Help, Showtime, kicks, hand grab, wall brake, grip fling,
tethers, point jump, handstand polish, jump sounds and web aim.

Publication starts from live NativeAnimation main
`2a200a27944f9f0d572a2fd8305b46328f4464a5` (after PR #5), preserving history.
The owner explicitly authorized this CURRENT release.

Exact tree parity policy (same as before, verify with Git blob IDs and modes):
- All tracked files other than the two below match the working source exactly.
- `README.md` is publication-specific documentation.
- This provenance document is additional publication-only documentation.
- `.github/workflows/release.yml` remains deliberately omitted. No workflow, rule
  change or automatic publication is added.
- The existing `test logs` directory is unchanged from main and matches
  `9e8d7cb` (same four files and blobs).

Windows build of `9e8d7cb` (core tests 955/955 locally; CI CTest and Python
protocol tests):
https://github.com/tyronmiller55-spec/SpidyVR/actions/runs/44624649131
Release asset `Spidy-0.8.7-na-beta1-win64-9e8d7cb.zip` (unpacks to
`Spidy-0.8.7-player-torso-9e8d7cb`), SHA256
`0018c3f537d6a6fd7048b4a06ac93f8010513696ce3047d3d7f823e87d659d54`,
18,515,954 bytes.

Known limits going into this CURRENT (see the README): Showtime camera uses
stock collision only; finishers log only, with no button; handstands still
rarely catch; no air dodge, ragdoll, trigger-squeeze cancel, or web-line rope
physics.

## Earlier integration — Nov 13, 2026 (46195f7)

Authoritative working source:
`46195f712689a8811aa3695b261a1e01c29b6908`
https://github.com/tyronmiller55-spec/SpidyVR/commit/46195f712689a8811aa3695b261a1e01c29b6908

Branch `feat/c6a8279-ports`: the build the owner played on Nov 13, 2026, in a
session of about 20 minutes from 10:24 PM PST (stamp `46195f7`). The stack is
`0a593c0` plus HYBRID movement and v2, move haptics, a stable heading, passive
legs, quick sidestep, handstand H1, camera modes (ANIM HEAD RIDE, SHOULDER
LIMIT, SNAP REALIGN 360), and the ported Nov 13 playtest fixes (fresh-push flip
break, air-crouch hysteresis, air facing sync retired).

Publication starts from live NativeAnimation main
`d2e5ec72dfd28fd1ba65c4282ef66a115e047eaf` (after PR #4), preserving history.
The user approved merging the previous commits and updating the CURRENT latest
beta to the last version they played at 11:43 PM PST Nov 13, 2026 (`t56u`),
and confirmed the testers' release is the one labeled CURRENT (`t57u`). That
approval is not a request to post to Discord.

Exact tree parity policy (same as before, verify with Git blob IDs and modes):
- All tracked files other than the two below match the working source exactly.
- `README.md` is publication-specific documentation.
- This provenance document is additional publication-only documentation.
- `.github/workflows/release.yml` remains deliberately omitted. No workflow, rule
  change or automatic publication is added.
- The existing `test logs` directory is unchanged from main and from `46195f7`.

Windows build of `46195f7` (22/22 CTest, Python protocol tests passed):
https://github.com/tyronmiller55-spec/SpidyVR/actions/runs/43540575990
Release asset `Spidy-0.8.6-win64-c6a8279-ports-46195f7.zip` (unpacks to
`Spidy-0.8.6-player-torso-46195f7`), SHA256
`307cff6a7d02f570d515c39c7d48d920373312edb6dfefb691dcb0e0e253e47b`,
18,260,967 bytes.

Known limits going into this CURRENT (fixes in progress, not in this source):
web drops on game hitches, arms deforming in animations, handstands rarely
catching, and weak stabilization outside animation.

## Earlier integration — Nov 12, 2026 (0a593c0)

Authoritative working source:
`c342baa570c6c451594b8aa2da2e2b6befb545f1`
https://github.com/tyronmiller55-spec/SpidyVR/commit/c342baa570c6c451594b8aa2da2e2b6befb545f1

Branch `docs/publish-0a593c0`: the tested build `0a593c0a7e117b29be6f469bdc056963e5564ade`
(branch `feat/legs-yx-hold`) plus one documentation-only commit (docs/CHANGELOG.md,
CAMERA_AND_SHOOTERS.md, LEG_HOLD.md, OWNERSHIP.md, PLAYERS.md, POINT_JUMP.md). Every
non-documentation path is identical to `0a593c0`.

Publication starts from live NativeAnimation main
`67b231c7881bbbd24777f68652d985513606953f` (after PR #3 and the README Download commit), preserving history. The
user approved publishing the last tested build at 05:14 PST Nov 12, 2026 (`t72u`);
that build was played in the user's 37-minute session from 03:49 PST Nov 12.

Exact tree parity policy (same as before, verify with Git blob IDs and modes):
- All tracked files other than the two below match the working source exactly.
- `README.md` is publication-specific documentation.
- This provenance document is additional publication-only documentation.
- `.github/workflows/release.yml` remains deliberately omitted. No workflow, rule
  change or automatic publication is added.

Cumulative over the previous release build `d0584e7`: `07447b8` (camera motion
amounts, HEAD ANGLE, SHOOTERS: LOCKED TO ARM, findable camera/shooter/legs sections,
LEG CONTROL with REALISTIC FLIPS, same-frame flip break and grip cancel, jumps
animated to the landing), `c128662` POINT JUMP, `bec50c8` LEG TOGGLE (replaced),
`694861c` PUNCH VIEW EASE, `0a593c0` LEG HOLD on Y+X.

Windows build of `0a593c0` (11/11 CTest, Python protocol tests passed):
https://github.com/tyronmiller55-spec/SpidyVR/actions/runs/43193535133
Release asset `Spidy-0.8.6-legs-yx-0a593c0-win64.zip`, SHA256
`ddaa502d9b346a031d175d200dc12675076b9f80be34233364e887f25b1dfaa1`.

## Earlier integration — Nov 9, 2026 (fbd114e)

Authoritative working source:
`fbd114ec56f9d9fe4f42e89de8697e7f6c1fb211`
https://github.com/tyronmiller55-spec/SpidyVR/commit/fbd114ec56f9d9fe4f42e89de8697e7f6c1fb211

Branch: `fix/review-launch-run-softball` (includes `fd56775` cancel/position/sliders
and `40c0cb9` session summary on top of earlier `09526f1`).

Publication starts from live NativeAnimation main
`689b1625d91f11a62a95c0b9e9da51a4c54c2bdb`, preserving the owner's already-merged
PR2 and its ancestry. The user explicitly approved integration at 09:41 PST
Nov 9, 2026 (`t29u`). That approval is not headset acceptance or a request to
post to Discord. In-progress ownership-update work on a separate working-repo
branch is intentionally excluded.

Exact tree parity policy (verify with Git blob IDs):
- All runtime, test, build-tool, resource, licence and other tracked files match
  the authoritative working source byte-for-byte.
- `README.md` is publication-specific documentation.
- This provenance document is additional publication-only documentation.
- `.github/workflows/release.yml` remains deliberately omitted, as in the earlier
  public snapshot. No workflow, rule change or automatic publication is added.

New cumulative behavior relative to the prior 09526f1 publication (also listed in
the README):
- No-shot grip cancel stay until another native animation starts.
- Position lock at animation↔SpidyVR handoffs (actor feet authority + residual logs).
- Point-launch facing toward momentum (headset still reports incorrect; not claimed fixed).
- Run speed slider (SpidyVR ground run only) with hand-back blend to native sprint.
- Slow-mo length slider through 1:30 plus INFINITE.
- Wrist marker smoothing shared with shot aim.
- Soft lock for grip webs and matching trigger web-ball enemy picks.
- Shareable session `-summary.json` beside the full report.

Verified Windows build from the exact working source:
https://github.com/tyronmiller55-spec/SpidyVR/actions/runs/42578019609

- 6/6 CTest suites and 192 Python tests across the protocol modules passed.
- Packaged embedded-Python import smoke passed. Windows builds compile XR/engine
  callers, but tests do not run the live game or headset.
- Workflow inputs `publish=false`, empty `tag`; commit/tag, release and Discord
  steps were skipped. Existing artifact ID13656610376, 18,133,220 bytes.
- Exact downloaded original ZIP SHA256:
  `5d7ae797ccbfa373471a7dab1b6adb2358be005ea69e97431c13f081c4d2e342`.
- CRC/safe-path checks, 91 entries, 41 AMD64 PE32+ binaries, module versions 0.8.5.0,
  required rays export, matching Command v7 host/rays and compiled source
  `fbd114e` verified. Standard VC++ x64/OpenXR prerequisites remain unchanged.

Existing owner-delivered ZIP name:
`Spidy-0.8.5-review-fixes-fbd114e-win64.zip`.
No new gameplay build is needed for README/provenance/workflow-policy differences.
No binaries, personal settings/logs, local build output or secrets are committed.
No new release/tag or Discord message is part of this integration.

**Still experimental:** exact-new-build headset validation remains pending.
Point-launch facing is reported still incorrect. Ownership-update redesign
(animation owns ground/parkour/jumps/landings; SpidyVR owns air and wallrun) is
in progress separately and is not included. Preserve settings and extract the
whole ZIP into a new writable folder; never mix modules. Undecided procedural-leg
bindings/directions and genuine native strafe clips/control hooks remain separate
gates. No new mechanic is claimed for those items.

## Earlier cumulative integration 09526f1 — retained historical record — Nov 8, 2026

Authoritative working source:
`09526f19f00b54819641f0bde080894105b10e85`
https://github.com/tyronmiller55-spec/SpidyVR/commit/09526f19f00b54819641f0bde080894105b10e85

Publication starts from live NativeAnimation main
`6436391f763cdf8e6cc5c9e0b284a6dca3a83c66`, preserving the owner's already-merged
PR1 and its ancestry. The user explicitly approved integration at 17:32 PST.
That approval is not headset acceptance or a request to post to Discord.

Exact tree parity policy (verify with Git blob IDs):
- All runtime, test, build-tool, resource, licence and other tracked files match
  the authoritative working source byte-for-byte.
- `README.md` is publication-specific documentation.
- This provenance document is additional publication-only documentation.
- `.github/workflows/release.yml` remains deliberately omitted, as in the earlier
  public snapshot. No workflow, rule change or automatic publication is added.

The source includes the cumulative action-origin/contact-only punch/ground-owner
repairs, indicator/cancel slice, player upper-torso solve/camera-anchor/actual-hand
work and remaining feedback-consumer fixes. Detailed contracts and caveats are in
`NATIVE_ARM_FEEDBACK_PLAYTEST.md`, `PLAYER_UPPER_TORSO_CONTRACT.md`,
`PLAYER_UPPER_TORSO_PLAYTEST.md`, `FEEDBACK_CANCEL_PLAYTEST.md` and
`ACTION_FRAME_PLAYTEST.md` in this directory.

Verified Windows build from the exact working source:
https://github.com/tyronmiller55-spec/SpidyVR/actions/runs/42544305988

- 6/6 CTest suites and 187 Python tests across seven modules passed.
- Packaged embedded-Python import smoke passed; five selected portable suites
  also passed. Windows builds compile XR/engine callers, but tests do not run the
  live game or headset.
- Workflow inputs `publish=false`, empty `tag`; commit/tag, release and Discord
  steps were skipped. Existing artifact ID13642064266, 18,123,529 bytes.
- Exact downloaded original ZIP SHA256:
  `f560c7b42669da8281170132a3f384ea32c9f30e4bfd340e2bff4ceee35fd4bc`.
- CRC/safe-path checks, 90 entries, 41 AMD64 PE32+ binaries, module versions0.8.5.0,
  required rays export, matching Commandv7 host/rays and compiled source09526f19f0
  verified. All21 packaged Python tools matched the source after newline
  normalization. Standard VC++ x64/OpenXR prerequisites remain unchanged.

Existing owner-delivered ZIP name:
`Spidy-0.8.5-native-feedback-09526f1-win64.zip`.
Its unique internal root retains the historical prefix
`Spidy-0.8.5-player-torso-09526f1`. The filename is not an old binary relabel:
compiled source, build log and original artifact digest establish new code.
No new gameplay build is needed for README/provenance/workflow-policy differences.
No binaries, personal settings/logs, local build output or secrets are committed.
No new release/tag or Discord message is part of this integration.

**Still experimental:** exact-new-build headset alignment/performance, actual
physical damage, indicator readability, no-shot cancellation, supported-ground
release and air/wallrun transitions need runtime evidence. Latest uploaded logs
stamp older78eabb8, not this cumulative build. Preserve settings and extract the
whole ZIP into a new writable folder; never mix modules. Undecided procedural-leg
bindings/directions, genuine native strafe clips/control hooks and an older crash
dump/stack remain separate gates. No new mechanic is claimed for those items.

## Earlier compatibility snapshot — retained historical record

The following describes the preceding snapshot, not current source or current
integration status:

# Native Animation 0.8.5 compatibility source provenance

This review snapshot derives from working commit
`78eabb802448078f98061675c616bdaa8f51fa8a`:
https://github.com/tyronmiller55-spec/SpidyVR/tree/native-animation-085-compat

It merges upstream 0.8.5 `5374ee2c4ad8999a09470278fa6503a1280dd130`
with four-fix baseline `6b5dab8e8bd2ea5c7531003494e148a7c3cbf102`.
Computed merge base: `bdd4c9150f81148c1175387c3833bb299b254e97`.

Windows test-build evidence:
https://github.com/tyronmiller55-spec/SpidyVR/actions/runs/42491838485
Consult its actual conclusion and artifacts; this document does not assert success.

The public repo retains its source-snapshot model: workflows are omitted.
Apart from this document and omitted workflow, source matches the working commit.
Existing main branches are not overwritten; this is a review branch/PR.

Modified GPL-3.0 community Native Animation playtest, not an official upstream
release. Headset behavior requires user testing. Extract the entire package
outside the game install, retaining all subfolders, then run Spidy Launcher.exe.
