# Research: sources/linux/arch/sh/kernel/cpu/sh4a/pinmux-sh7786.c

## Purpose
Registers the SH7786 pin function controller MMIO range with the SH PFC subsystem so the shared `pfc-sh7786` implementation can manage pin ownership and alternate functions.

## Important APIs/Data Structures
- `sh7786_pfc_resources[]` defines the PFC window `0xffcc0000-0xffcc008f`.
- `plat_pinmux_setup()` wraps `sh_pfc_register("pfc-sh7786", ...)`.

## Control Flow
This file executes only through `arch_initcall`. Once registration succeeds, the SH PFC layer owns further pin controller behavior.

## Dependencies
Uses `<cpu/pfc.h>` and standard resource declarations. Pin definitions and GPIO behaviors are external to this stub.

## Integration Points
Connects SH7786 architecture setup with the `pfc-sh7786` controller implementation used by later device and board initialization paths.

## Risks
The file does not validate register accessibility or pin-table compatibility; failures surface only when registration fails or when later devices cannot request the expected mux state.

## Test/Build Signals
Build signal is successful compilation with SH7786 PFC support. Runtime signals are successful registration and correct mux behavior for peripherals on SH7786 boards.
