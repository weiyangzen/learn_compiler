# Research: sources/linux/arch/arm64/include/asm/dcc.h

## Purpose
Wraps the Arm debug communications channel registers for status reads and byte-oriented input/output.

## Important APIs/Data Structures
- Functions and entry points: `__dcc_getstatus`, `__dcc_getchar`, `__dcc_putchar`, `read_sysreg`.
- Important macros/constants: `__ASM_DCC_H`.

## Control Flow
Reads and writes are followed by `isb()` to prevent speculative status checks from racing ahead of the actual DCC access, which is the main behavioral guarantee of the header.

## Dependencies
- Direct header dependencies: `<asm/barrier.h>`, `<asm/sysreg.h>`.

## Integration Points
Useful to low-level debug paths that need serial-like communication without a normal console driver.

## Risks
The interface is tiny but timing-sensitive; dropping the barriers reopens exactly the ordering issue documented in the comment block.

## Test/Build Signals
This is a header-only contract, so the main build signal is successful inclusion and use by arm64 translation units rather than a standalone test target.
