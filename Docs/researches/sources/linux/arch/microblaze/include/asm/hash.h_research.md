# Research: sources/linux/arch/microblaze/include/asm/hash.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/hash.h`. It acts as a contract consumed by C or assembly code in the same architecture area. Fortunately, most people who want to run Linux on Microblaze enable both multiplier and barrel shifter, but omitting them is technically a supported configuration. With just a barrel shifter, we can implement an efficient constant multiply using shifts and adds. GCC can find a 9-step solution, but this 6-step solution was found by Yevgen Voronenko's implementation of the Hcub algorithm at http://spiral.ece.cmu.edu/mcm/gen.html. That software is really not designed for a single multiplier this large, but if you run it enough times with different seeds, it'll find several 6-shift, 6-add sequences for computing x * 0x61C88647. They are all c = (x << 19) + x; a = (x << 9) + c; b = (x << 23) + a; return (a<<11) + (b<<6) + (c<<3) - b; with variations on the order of the final add. Without even a shifter, it's hopless; any hash function will suck.

## Important APIs/Data Structures
Declared entry points/helpers: __hash_32. Macro surface: _ASM_HASH_H, HAVE_ARCH__HASH_32.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as __hash_32. Compile-time flow is shaped by macros like _ASM_HASH_H, HAVE_ARCH__HASH_32, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably __hash_32.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
