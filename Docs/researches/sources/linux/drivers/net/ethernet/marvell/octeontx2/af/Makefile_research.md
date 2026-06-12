# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/Makefile

## Purpose
Defines Kbuild objects for the OcteonTX2 RVU Admin Function and mailbox support, including CN20K-specific AF components.

## Important APIs/Data Structures
- `ccflags-y += -I$(src)` makes local AF headers available to subdirectory sources.
- `obj-$(CONFIG_OCTEONTX2_MBOX) += rvu_mbox.o` builds the mailbox object.
- `obj-$(CONFIG_OCTEONTX2_AF) += rvu_af.o` builds the Admin Function object.
- `rvu_mbox-y := mbox.o rvu_trace.o` groups mailbox and tracing code.
- `rvu_af-y := ...` aggregates CGX/RPM, RVU core, NPA/NIX/NPC, debugfs, PTP, CPT, devlink, switch, SDP, MCS, representor, and CN20K files.

## Control Flow
Kbuild composes `rvu_mbox.o` and `rvu_af.o` from the listed compilation units according to the active config. CN20K files are statically included in `rvu_af-y`, so compile-time chip checks inside those files gate runtime behavior.

## Dependencies
Depends on `CONFIG_OCTEONTX2_MBOX` and `CONFIG_OCTEONTX2_AF`. The object list assumes local include paths resolve `rvu.h`, `mbox.h`, `cn20k/*.h`, and peer AF headers.

## Integration Points
This file is where the listed CGX and CN20K sources become part of the AF module. It connects `cgx.c`, CN20K mailbox setup, CN20K debugfs, and CN20K NIX/NPA/NPC handlers into the broader RVU AF driver.

## Risks
- Adding chip-specific files unconditionally to `rvu_af-y` requires all symbols referenced there to be available across supported configurations.
- Ordering in `*-y` rarely matters for linking, but missing objects for exported handlers or debugfs printers would cause link failures.
- The local include flag can hide include-path assumptions that differ in out-of-tree builds.

## Test/Build Signals
Primary signal is a successful `CONFIG_OCTEONTX2_AF` build and link. Runtime signals include AF probe on supported chips and CN20K paths returning early on non-CN20K devices where intended.
