# Research: sources/linux/arch/mips/include/asm/sibyte/bcm1480_mc.h

## Purpose
This header defines BCM1280/BCM1480 memory-controller field macros. It is the semantic companion to register-address headers: instead of telling code where a register lives, it tells code how to compose and decode the register contents for channel interleave, chip-select layout, DRAM commands, timing, DLL/drive tuning, ODT, and ECC reporting.

## Important APIs/Data Structures
The file uses the standard SiByte macro pattern: `S_` shift constants, `M_` masks, `V_` value encoders, `G_` extractors, and `K_` symbolic field values. High-value families are:
- `V_BCM1480_MC_CONFIG_DEFAULT` and the `K_BCM1480_MC_CS*` mode constants for top-level channel/chip-select layout.
- Chip-select address-map fields for start/end, row, column, and bank-address selection.
- DRAM command/mode field families for command issue, mode register programming, and DRAM type selection.
- Clock, ODT, DLL, drive, and timing fields for electrical and protocol tuning.
- Global ECC/interleave/performance-counter fields near the end of the file.

There are no C structs or functions. The practical data model is a set of 64-bit register layouts described entirely through macros.

## Control Flow
There is no runtime control flow in the header itself. The implied consumer flow is:
1. Build a controller configuration word from `V_BCM1480_MC_*` fields.
2. Program chip-select ranges and address-bit mappings.
3. Issue DRAM commands and mode-register writes.
4. Program clock, DLL, drive, ODT, and timing registers.
5. Read or clear global ECC/interleave state during diagnostics.

The file also uses compile-time control flow via `SIBYTE_HDR_FEATURE(1480, PASS2)`. Pass-2-only definitions gate ODT, extended mode/timing fields, ECC status support, and several electrical tuning knobs.

## Dependencies
The only direct include is `asm/sibyte/sb1250_defs.h`. That dependency is essential because this header is built entirely out of `_SB_MAKEMASK`, `_SB_MAKEVALUE`, `_SB_GETVALUE`, `_SB_MAKEMASK1`, and `SIBYTE_HDR_FEATURE(...)`.

## Integration Points
This header is meant to be paired with BCM1480 register-address definitions, especially memory-controller register offsets from `bcm1480_regs.h`, and then used through CSR access helpers defined in the common SiByte headers. Firmware, board-init, or low-level kernel code would combine:
- An address macro from the register map.
- A field-composition macro from this file.
- A read/write primitive such as `SBWRITECSR`/`SBREADCSR`.

The global ECC and channel-interleave fields also integrate with memory-error handling and platform diagnostics.

## Risks
- Revision sensitivity is a major risk. Code that assumes PASS2-only fields exist will miscompile or misconfigure earlier revisions.
- The header exposes a very large surface area of raw bitfields, so mixing fields from unrelated registers is easy.
- Comments note unusual constraints such as `S_BCM1480_MC_COL10` being invalid and needing to be programmed as zero.
- The macros provide no validation for mutually incompatible chip-select or address-map combinations.
- ECC and timing fields are safety-critical; incorrect constants can produce silent memory corruption rather than obvious failures.

## Test/Build Signals
This is a header-only artifact, so the main build signal is successful compilation of low-level platform code under different `SIBYTE_HDR_FEATURES` settings, especially BCM1480 PASS1 versus PASS2. Useful validation signals are:
- No undefined macro references when building PASS1- and PASS2-targeted code.
- Consumers cleanly compile with the expected controller-register addresses.
- Platform bring-up or memory-init code exercises both default-value macros and explicit field composition without warnings about integer width or shift misuse.
