# Research: sources/linux/arch/mips/include/asm/mach-generic/mangle-port.h

## Purpose
Collects machine-specific constants, address-space definitions, register offsets, or override macros used by architecture code and low-level drivers. The header primarily serves as a compile-time map of platform conventions.

## Important APIs/Data Structures
Representative macros/constants: `__ASM_MACH_GENERIC_MANGLE_PORT_H`, `__swizzle_addr_b`, `__swizzle_addr_w`, `__swizzle_addr_l`, `__swizzle_addr_q`, `ioswabb`, `__mem_ioswabb`, `ioswabw`, `__mem_ioswabw`, `ioswabl`, `__mem_ioswabl`, `ioswabq`.

## Control Flow
There is usually no direct runtime control flow in the header. Instead, callers use the constants to branch, size regions, compute addresses, or select register bits while executing machine initialization and device-driver paths.

## Dependencies
Depends on surrounding MIPS architecture headers and, when included, generic helper headers that supply the underlying mechanisms these constants parameterize.

## Integration Points
Integration points are low-level architecture setup, memory and I/O mapping code, and drivers that need exact platform constants rather than generic defaults.

## Risks
The main risk is semantic drift between symbolic constants and the actual hardware or firmware contract. Since these definitions are reused widely, a single incorrect value can create broad initialization or I/O failures.
Endianness and byte-lane policies must match the host bus; otherwise drivers may appear to work for byte accesses while corrupting wider I/O operations or raw transfer paths.

## Test/Build Signals
Build signal is broad compile coverage wherever the macros are consumed. Runtime signals vary by header type but typically show up as successful mapping, register access, address translation, or platform bring-up.
