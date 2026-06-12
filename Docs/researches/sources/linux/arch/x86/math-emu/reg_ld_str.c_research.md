# Research: sources/linux/arch/x86/math-emu/reg_ld_str.c

## Purpose
Centralizes x87 emulator loads, stores, integer conversion, packed-BCD conversion, and environment save/restore logic for user-memory-facing instructions.

## Important APIs/Data Structures
- Load-side APIs: `FPU_load_extended()`, `FPU_load_double()`, `FPU_load_single()`, `FPU_load_int64()`, `FPU_load_int32()`, `FPU_load_int16()`, `FPU_load_bcd()`.
- Store-side APIs: `FPU_store_extended()`, `FPU_store_double()`, `FPU_store_single()`, `FPU_store_int64()`, `FPU_store_int32()`, `FPU_store_int16()`, `FPU_store_bcd()`.
- State APIs: `fldenv()`, `FPU_frstor()`, `fstenv()`, `fsave()`.
- Conversion helpers: `FPU_tagof()`, `FPU_round_to_int()`, and `normalize_no_excep()`.
- Uses `FPU_REG`, user-copy helpers from `uaccess.h`, and global emulator state such as `control_word`, `partial_status`, `top`, and register storage.

## Control Flow
- Load routines read user memory in the source format, classify zero/denormal/infinity/NaN, convert into internal extended format, and raise denormal exceptions when required.
- Store routines inspect tags and special encodings, round toward the target format’s precision and exponent range, set x87 exceptions/precision flags, and emit architecture-specific masked-invalid results.
- Integer and BCD stores round via `FPU_round_to_int()`, then range-check before writing native integers or packed decimal.
- `fldenv()`/`fstenv()` handle both 16-bit and 32-bit save-area layouts, update `top`, and rebuild tag semantics from saved state.
- `FPU_frstor()`/`fsave()` move the full 80-byte register image in stack order around the environment block.

## Dependencies
- Includes `fpu_emu.h`, `linux/uaccess.h`, `fpu_system.h`, `exception.h`, `reg_constant.h`, `control_w.h`, and `status_w.h`.
- Depends on many other emulator helpers: `FPU_normalize_nuo()`, `FPU_shrxs()`, `FPU_Special()`, `denormal_operand()`, `finit()`, and the user-access wrappers/macros.

## Integration Points
- This file is the main boundary between emulated x87 state and userspace memory.
- It backs x87 instructions such as `fld*`, `fst*`, `fist*`, `fbld`, `fbstp`, `fldenv`, `fstenv`, `frstor`, and `fsave`.
- Save/restore logic assumes the shared register array layout and the emulator’s current `top` convention.

## Risks
- The file comment explicitly warns about user-memory access and emulator reentrancy: other processes can alter emulator static state while faults or swapping occur.
- Format conversion rules are dense and highly compatibility-sensitive, especially for denormals, masked invalid stores, and 80486-specific behavior under `PECULIAR_486`.
- Because it handles both conversion and exception signaling, small rounding changes can alter architectural results and status flags together.

## Test/Build Signals
- No dedicated tests in the file.
- Runtime confidence comes from x87 load/store/state-save regression coverage, user-memory fault handling tests, and emulator conformance cases for integer/BCD conversion.
