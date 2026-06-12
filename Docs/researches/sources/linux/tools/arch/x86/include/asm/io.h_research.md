# Research: sources/linux/tools/arch/x86/include/asm/io.h

## Purpose
`io.h` supplies x86 tool-side MMIO read/write helpers and a 512-bit command submission helper using `MOVDIR64B`.

## Important APIs/Data Structures
- `build_mmio_read()` and `build_mmio_write()` generate inline `readb/readw/readl` and `writeb/writew/writel` functions.
- Relaxed and raw aliases map to barrier-free helper variants.
- On `__x86_64__`, `readq/writeq` and relaxed/raw 64-bit variants are also defined.
- `iosubmit_cmds512()` copies 64-byte units to a single MMIO destination using `movdir64b()`.

## Control Flow
Generated read/write functions execute one inline assembly `mov` with optional `"memory"` clobber. `iosubmit_cmds512()` walks the source buffer in 64-byte increments and invokes `movdir64b()` for each block.

## Dependencies
- Includes `linux/compiler.h`, `linux/types.h`, and `special_insns.h`.
- Falls through to `asm-generic/io.h` for generic definitions.
- Requires `__iomem` annotations and `__force` casts from the Linux type system.

## Integration Points
- Lets tools or shared headers compile code that expects kernel-style MMIO APIs.
- `iosubmit_cmds512()` integrates with device paths that expose 512-bit command queues and relies on CPU feature checks by callers.
- `special_insns.h` provides the low-level MOVDIR64B encoding.

## Risks
- Relaxed/raw variants intentionally omit barriers; using them where ordering is required can break device protocols.
- `iosubmit_cmds512()` assumes the destination is 64-byte aligned and the CPU supports MOVDIR64B.
- Inline assembly constraints are architecture-sensitive and can fail under unsupported compilers or non-x86 builds.

## Test/Build Signals
- Compile tests should cover both 32-bit and 64-bit x86 configurations.
- Runtime tests require real or emulated MMIO and must validate ordering expectations externally.
- `iosubmit_cmds512()` is best tested behind explicit CPU feature gating.
