# Research: sources/linux/arch/powerpc/include/asm/fprobe.h

## Purpose
Adds the minimal PowerPC override required for generic fprobe support. The only architecture-specific behavior here is how the fprobe header pattern is matched on 64-bit kernels.

## Important APIs/Data Structures
- Includes `asm-generic/fprobe.h` for the real implementation.
- Redefines `FPROBE_HEADER_MSB_PATTERN` on `CONFIG_64BIT`.

## Control Flow
- There is no runtime logic in this header.
- At compile time, 64-bit builds replace the generic top-bit match pattern with one derived from `PAGE_OFFSET`.

## Dependencies
- Depends entirely on the generic fprobe interface plus the architecture `PAGE_OFFSET` definition.

## Integration Points
- Used by fprobe/ftrace-like probing code that needs to recognize valid instrumentable locations.
- The overridden pattern affects how probe metadata is interpreted on PPC64.

## Risks
- An incorrect MSB pattern would cause false matches or missed matches in probe setup.
- Because the header is so small, changes here have broad effect but little local visibility.

## Test/Build Signals
- Compile-time coverage is straightforward because the header only participates in PPC fprobe builds.
- Runtime issues would appear as failed probe placement or invalid address classification on PPC64.
