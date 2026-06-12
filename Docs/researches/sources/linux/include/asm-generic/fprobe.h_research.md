# Research: sources/linux/include/asm-generic/fprobe.h

## Purpose
Declares generic fprobe architecture hooks and defaults for function-entry probing.

## Important APIs/Data Structures
- Macros and aliases: `__ASM_GENERIC_FPROBE_H__`, `ARCH_DEFINE_ENCODE_FPROBE_HEADER`, `FPROBE_HEADER_MSB_SIZE_SHIFT`, `FPROBE_HEADER_MSB_MASK`, `FPROBE_HEADER_MSB_PATTERN`, `arch_fprobe_header_encodable(fp)`, `arch_encode_fprobe_header(fp, size)`, `arch_decode_fprobe_header_size(val)`, `arch_decode_fprobe_header_fp(val)`.

## Control Flow
There is no runtime dispatch in this header; control flow is selected by preprocessor guards, configuration symbols, and architecture overrides during compilation. Configuration branches visible here include `CONFIG_64BIT`.

## Dependencies
- Includes: `<linux/bits.h>`.
- Configuration symbols: `CONFIG_64BIT`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through macro aliases consumed by generic kernel headers. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- The main risk is treating this fallback as universally correct: many asm-generic headers are defaults that an architecture may need to override for correctness or performance.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_64BIT`.
