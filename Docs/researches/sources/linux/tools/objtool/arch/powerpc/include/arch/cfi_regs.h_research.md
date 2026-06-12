# Research: sources/linux/tools/objtool/arch/powerpc/include/arch/cfi_regs.h

## Purpose

`cfi_regs.h` defines PowerPC register indexes for objtool's generic CFI state. It gives objtool a stack pointer alias and a return-address slot while preserving room for the 32 general-purpose registers.

## Important APIs and Data Structures

- `CFI_BP` is defined as register 1.
- `CFI_SP` aliases `CFI_BP`, matching PowerPC's stack pointer register usage.
- `CFI_RA` is index 32.
- `CFI_NUM_REGS` is 33, sizing all CFI register arrays.

## Control Flow

This header has no runtime control flow. The constants feed CFI-state initialization and any generic code that indexes the PowerPC register array.

## Dependencies

The definitions are included by `objtool/cfi.h` and must align with PowerPC decoder register names in `arch_reg_name[]`.

## Integration Points

`arch/powerpc/decode.c` initializes the CFA using `CFI_SP` and the initial return address using `CFI_RA`. Generic `check.c` allocates CFI states using `CFI_NUM_REGS`.

## Risks

The naming of `CFI_BP` as register 1 is a compatibility alias; PowerPC does not use x86-style base pointer semantics here. Any generic code assuming `CFI_BP` means a frame pointer would misinterpret PowerPC state unless guarded by architecture behavior.

## Test and Build Signals

Build signals include matching array sizes for `arch_reg_name[]`. Runtime signals include stable initial CFI state for PowerPC functions and no out-of-range CFI accesses in validation paths.
