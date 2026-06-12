# Research: sources/linux/arch/microblaze/include/asm/cpuinfo.h

## Purpose
This header defines architecture-facing constants, declarations, or inline helpers for `sources/linux/arch/microblaze/include/asm/cpuinfo.h`. It acts as a contract consumed by C or assembly code in the same architecture area. Generic support for queying CPU info

## Important APIs/Data Structures
Primary declared types: cpu_ver_key, family_string_key, cpuinfo. Declared entry points/helpers: setup_cpuinfo, setup_cpuinfo_clk, set_cpuinfo_static, set_cpuinfo_pvr_full, of_property_read_u32, fcpu. Macro surface: _ASM_MICROBLAZE_CPUINFO_H.

## Control Flow
There is no runtime flow local to a header; instead it feeds call sites with declarations such as setup_cpuinfo, setup_cpuinfo_clk, set_cpuinfo_static, set_cpuinfo_pvr_full, of_property_read_u32, fcpu. Compile-time flow is shaped by macros like _ASM_MICROBLAZE_CPUINFO_H, which alter inlining, constants, or generated assembly interfaces.

## Dependencies
Direct includes: #include <linux/of.h>. Externally provided symbols referenced here: extern const struct cpu_ver_key cpu_ver_lookup[], extern const struct family_string_key family_string_lookup[], extern struct cpuinfo cpuinfo. Downstream dependencies are the architecture C and assembly units that include this header and rely on its constants or declarations remaining synchronized.

## Integration Points
Its visible integration points are the declarations that other units consume, notably setup_cpuinfo, setup_cpuinfo_clk, set_cpuinfo_static, set_cpuinfo_pvr_full, of_property_read_u32, fcpu.

## Risks
Header-level drift is easy to miss because breakage often appears in distant consumers; declarations, macros, and generated-offset assumptions must stay synchronized with assembly and C users.

## Test/Build Signals
This header is validated indirectly by successful compilation of its consumers. There are no local tests in the file; breakage usually appears as compile failures, assembler offset mismatches, or runtime faults in architecture code using these definitions.
