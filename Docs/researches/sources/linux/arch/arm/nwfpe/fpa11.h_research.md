# Research: sources/linux/arch/arm/nwfpe/fpa11.h

## Purpose
This header defines the per-thread FPA11 emulator state, access macros, and public entry points shared across the NetWinder floating-point emulator implementation.

## Important APIs/Data Structures
- `GET_FPA11()` and `GET_USERREG()` locate the current thread’s FP state and saved user register frame.
- `struct roundingData` carries SoftFloat rounding mode, precision, and accumulated exception flags.
- `FPREG` is the packed 12-byte register union that can hold single, double, or optional extended values.
- `FPA11` is the packed exported emulator state: 8 FP registers, `fpsr`, `fpcr`, per-register type tags, and `initflag`.
- Declares external interfaces such as `nwfpe_init_fpa`, `EmulateAll`, `EmulateCPDO`, `EmulateCPDT`, and `EmulateCPRT`.

## Control Flow
- No executable control flow; this is the ABI and state-definition header.
- Comments document layout invariants because the structure is exported to userspace and must match `struct user_fp` expectations.

## Dependencies
- Includes `linux/thread_info.h`, `fpsr.h`, `milieu.h`, and `softfloat.h`.
- Assumes the ARM thread-info layout and `union fp_state` allocation used by the kernel trap code.

## Integration Points
- Shared across all NWFPE source files in this subset.
- The layout is validated indirectly by module initialization in [`sources/linux/arch/arm/nwfpe/fpmodule.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpmodule.c).
- Access macros are used heavily by inline helpers in [`sources/linux/arch/arm/nwfpe/fpa11.inl`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm/nwfpe/fpa11.inl).

## Risks
- Layout stability is critical because userspace-visible state and assembly trap code both depend on exact offsets and size.
- The packed/aligned representation can be fragile across compiler changes.
- Changing access macros would affect almost every emulator source file.

## Test/Build Signals
- Build signal is successful compilation and structure-size validation at module init time.
- Runtime confidence comes from correct save/restore of FP state and proper emulator operation across context switches.
- No direct tests are embedded here.

