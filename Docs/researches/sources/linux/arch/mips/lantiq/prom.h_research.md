# Research: sources/linux/arch/mips/lantiq/prom.h

## Purpose
- Defines the shared Lantiq SoC descriptor structure and the two platform hooks every Lantiq SoC implementation must provide.

## Important APIs/Data Structures
- `struct ltq_soc_info` carries SoC name, major/minor revision data, part number, type code, synthesized system-type string, and DT compatible string.
- `ltq_soc_detect()` and `ltq_soc_init()` are the two required extern hooks.

## Control Flow
- No executable flow lives here; the header specifies the data contract between common Lantiq PROM code and each SoC-specific implementation.

## Dependencies
- Consumed by the generic Lantiq PROM and clock code plus Falcon/XWAY SoC-specific detection and initialization files.

## Integration Points
- This header is the glue that lets common code treat XWAY and Falcon uniformly while still relying on SoC-local detection and setup.

## Risks
- Structure-layout changes propagate to every caller, so an apparently small field edit can break formatted system strings or SoC-type dispatch elsewhere.

## Test/Build Signals
- Compile success across all Lantiq translation units is the immediate signal.
- At runtime, correctness is visible through accurate `SoC:` identification strings and successful calls into SoC-specific init routines.
