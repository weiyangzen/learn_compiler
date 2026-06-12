# Research: sources/linux/arch/xtensa/include/uapi/asm/sigcontext.h

## Purpose
- Defines the userspace-visible saved CPU context embedded in Xtensa signal frames.

## Important APIs/Data Structures
- `struct sigcontext` with saved PC, PS, loop registers, shift/accumulator state, the first 16 address registers, and a pointer to extended registers.

## Control Flow
- This is a fixed ABI struct used by signal delivery and return code to serialize and restore architectural state.

## Dependencies
- No strong local dependencies beyond standard scalar types.

## Integration Points
- Consumed by kernel signal-frame construction, libc signal trampolines, debuggers, and crash dump tooling.

## Risks
- Signal-context layout drift breaks userspace restore paths and offline unwind/debug tools immediately.

## Test/Build Signals
- Runtime signal is correct signal delivery and `rt_sigreturn` restoration of user register state.
