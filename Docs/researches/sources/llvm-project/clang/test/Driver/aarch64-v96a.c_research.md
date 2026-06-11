# Research: sources/llvm-project/clang/test/Driver/aarch64-v96a.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-v96a.c`
Purpose: Armv9.6-A driver test covering default `+cmpbr` and many opt-in feature suffixes (`+f8f16mm`, `+f8f32mm`, `+lsfe`, `+sme2p2`, `+ssve-aes`, `+sve2p2`, `+sve-aes2`, `+sve-bfscale`, `+sve-f16f32mm`, `+lsui`, `+occmo`, `+pops`). Integration role: this is a visible catalog of newly surfaced AArch64 feature names accepted by the driver. Risk: very broad string-level surface area makes this file easy to break with renames or feature regrouping.
