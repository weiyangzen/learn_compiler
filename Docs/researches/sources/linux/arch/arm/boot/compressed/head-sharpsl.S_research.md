# Research: sources/linux/arch/arm/boot/compressed/head-sharpsl.S

## Purpose
This startup fragment autodetects the machine type for several Sharp Zaurus/SharpSL devices because their bootloader does not pass a machine ID. It probes hardware identifiers and writes the detected `MACH_TYPE_*` into `r7` before the common boot path continues.

## Important APIs/data structures
- `__SharpSL_start` is the entry label.
- Inline constants describe CPU IDs, chip IDs, register addresses, and machine-type values for Tosa, Poodle, Corgi, Shepherd, Husky, Spitz, Akita, and Borzoi.
- `get_flash_ids` is a helper routine that interrogates the NAND controller for manufacturer and chip IDs.

## Control flow
- The code first probes for the TC6393 chip to identify Tosa.
- It then distinguishes PXA270 from earlier CPUs and uses combinations of W100 graphics chip presence, flash size, and second-SCOOP-chip detection to separate the remaining handheld models.
- Once a match is found, it leaves the chosen `MACH_TYPE_*` value in `r7` and exits through `.SHARPEND`.

## Dependencies
- Depends on `CONFIG_PXA_SHARPSL`; otherwise it intentionally fails the build with `#error`.
- Uses fixed hardware register addresses expected by these devices' boot environments.

## Integration points
- Supplies a machine ID that later ARM boot code and board support rely on when the bootloader omitted it.

## Risks
- The detection logic depends on direct raw hardware probes very early in boot; any board revision differences or timing issues can misidentify the machine.
- Because the bootloader provides no machine ID, there is no fallback source of truth if probing fails.

## Test/build signals
- Runtime validation is successful boot of the correct SharpSL board support after autodetection.
- Misidentification would usually appear as the kernel booting with the wrong machine type and failing later in platform setup.
