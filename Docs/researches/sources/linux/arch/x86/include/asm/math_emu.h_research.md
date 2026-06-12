# Research: sources/linux/arch/x86/include/asm/math_emu.h

## Purpose
Defines the minimal per-fault record layout used by the legacy x86 math emulator path.

## Important APIs/Data Structures
- `struct math_emu_info` contains the original fault EIP and a pointer to `struct pt_regs`.

## Control Flow
- There is no executable logic here; the struct documents and matches the stack layout that follows a device-not-present exception on older x86 CPUs.

## Dependencies
- Depends on `asm/ptrace.h` for the register frame type.

## Integration Points
- Consumed by the old x87/math emulation code that interprets trap frames from 80386/80486-era device-not-present handling.

## Risks
- The structure is layout-sensitive. If trap entry layout assumptions change, the emulator would decode the wrong data.
- This is legacy support code, so the biggest risk is bitrot in rarely exercised configurations.

## Test/Build Signals
- The comments are the main signal: this is tied to a historical trap-frame ABI rather than general-purpose arithmetic emulation.
- Any build or test coverage comes indirectly from legacy x87-emulation configurations.
