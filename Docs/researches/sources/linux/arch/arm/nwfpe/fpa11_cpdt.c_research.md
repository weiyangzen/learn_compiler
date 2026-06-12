# Research: sources/linux/arch/arm/nwfpe/fpa11_cpdt.c

## Purpose
This file emulates FPA11 CPDT data-transfer instructions, including single-register loads/stores (`LDF`/`STF`) and multi-register transfers (`LFM`/`SFM`).

## Important APIs/Data Structures
- Inline helpers `loadSingle`, `loadDouble`, `loadExtended`, `loadMultiple`, `storeSingle`, `storeDouble`, `storeExtended`, and `storeMultiple` move values between userspace memory and `FPA11` register state.
- Exported handlers are `PerformLDF`, `PerformSTF`, `PerformLFM`, `PerformSFM`, and top-level `EmulateCPDT`.
- Uses `FPA11->fType[]`, `FPREG` layout, register access helpers from `fpmodule.inl`, and userspace accessors `get_user`/`put_user`.

## Control Flow
- Each transfer handler computes the base address from `Rn`, adjusts for PC-relative semantics, applies up/down plus pre/post-indexed addressing rules, and determines whether writeback occurs.
- `PerformLDF`/`PerformSTF` switch on transfer length to select single/double/extended helpers; `PerformSTF` also initializes rounding state and raises exceptions after narrowing conversions.
- `PerformLFM`/`PerformSFM` iterate over a register count, using `loadMultiple`/`storeMultiple` and wrapping register numbers modulo 8.
- `EmulateCPDT` is a simple opcode classifier that dispatches to the appropriate transfer handler.

## Dependencies
- Depends on `fpa11.h`, `softfloat.h`, `fpopcode.h`, `fpmodule.h`, `fpmodule.inl`, and `<linux/uaccess.h>`.
- Extended-precision support is conditional on `CONFIG_FPE_NWFPE_XP`.

## Integration Points
- Called from `EmulateAll()` via `EmulateCPDT`.
- Uses general-register accessors from [`sources/linux/arch/arm/nwfpe/fpa11.inl`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpa11.inl) and may raise exceptions via module glue in [`sources/linux/arch/arm/nwfpe/fpmodule.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpmodule.c).

## Risks
- Endianness-sensitive memory packing/unpacking is subtle, especially for double and extended formats.
- User-memory accesses can fault; correctness relies on the surrounding trap/fault handling infrastructure.
- Addressing-mode and writeback semantics must match the original FPA architecture exactly.

## Test/Build Signals
- Build signal is successful compilation against uaccess and SoftFloat APIs.
- Runtime validation is correct emulation of FP memory transfers, PC-relative addressing, register wrapping, and narrowing-store exception behavior.
- No standalone tests are included.

