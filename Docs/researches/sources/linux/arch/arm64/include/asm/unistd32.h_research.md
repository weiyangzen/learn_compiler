# Research: sources/linux/arch/arm64/include/asm/unistd32.h

## Purpose
- Provides the ARM64 compat-side bridge to the 32-bit ARM syscall number table.

## Important APIs/data structures
- Includes `asm/unistd_32.h` and defines `__NR_sync_file_range2` as an alias of `__NR_arm_sync_file_range` for source compatibility.

## Control flow
- There is no runtime logic; inclusion imports the 32-bit syscall namespace and adds one compatibility rename.

## Dependencies
- Depends on the generated or exported 32-bit ARM syscall header `asm/unistd_32.h`.

## Integration points
- Used by compat entry code and compat vDSO headers that need ARM32 syscall constants while building inside the ARM64 tree.

## Risks
- A wrong alias would not usually fail compilation but would redirect compat callers to the wrong syscall number.

## Test/build signals
- Compile-time compatibility with ARM32 syscall references is the main signal; there are no local runtime hooks.
