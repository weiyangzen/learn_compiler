# Research: sources/linux/arch/riscv/errata/mips/errata.c

## Purpose
This file implements MIPS-vendor errata patch selection for RISC-V, currently centered on replacing the PAUSE opcode on affected P8700-class CPUs.

## Important APIs/data structures
The main helpers are `errata_probe_pause()`, `mips_errata_probe()`, and `mips_errata_patch_func()`. The patch selection result is represented as a bitmask keyed by `ERRATA_MIPS_*` IDs.

## Control flow
`mips_errata_patch_func()` skips early-boot stage processing, probes whether the PAUSE erratum applies by checking both Kconfig and vendor extension availability, then iterates the alt-entry range. For matching `MIPS_VENDOR_ID` entries whose `patch_id` is in range, it patches text in place under `text_mutex` when the corresponding erratum bit is set.

## Dependencies
It depends on the alternative patching infrastructure, `text_mutex`/`patch_text_nosync()`, vendor-extension probing, MIPS vendor-extension identifiers, and the `ERRATA_MIPS_P8700_PAUSE_OPCODE` Kconfig symbol.

## Integration points
This is a vendor callback used by the RISC-V alternative/errata mechanism. It translates runtime CPU capability probing into concrete text patches against vendor-tagged alternative entries.

## Risks
Text patching is inherently risky. If vendor IDs or patch IDs are wrong, the kernel can patch the wrong instruction sequences. The file also assumes late-stage patching is sufficient and does not act in early boot.

## Test/build signals
Signals include successful build, correct detection of the XMIPSEXECTL vendor extension, and runtime confirmation that affected systems execute the patched PAUSE sequence.
