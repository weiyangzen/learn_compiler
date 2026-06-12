# Research: sources/linux/drivers/gpu/drm/i915/gt/shaders/clear_kernel/hsw.asm

## Purpose
This Haswell clear kernel is a GPU assembly program for PAVP buffer clearing. It clears assigned GRF registers with a configured word value and writes zero blocks to a render target to indirectly clear render/data cache contents.

## Important APIs/Data Structures
The "API" is the shader's CURBE and binding table contract. CURBE DW 1.0 supplies the render-cache block offset, DW 1.1 the clear word, DW 1.2 delay iterations, DW 1.3 instrumentation enable, and DW 1.5 slice/subslice topology. BTI 0 is the 2D clear surface; BTI 1 is an optional instrumentation buffer.

## Control Flow
The kernel saves the clear word, optionally runs instrumentation based on DW 1.3, derives half-slice, slice, EU, and thread-slot identifiers from `sr0`, updates the instrumentation histogram, delays in a decrement loop, writes two 16x16 zero media blocks through BTI 0, then loops through GRFs using indirect addressing and terminates with EOT.

## Dependencies
It depends on Haswell EU instruction encoding, `sendc` media block read/write descriptors, thread-spawner EOT semantics, and a driver-generated CURBE/surface state layout matching the comments.

## Integration Points
The assembly is source material for the generated clear-kernel binary used by i915 clear paths. Its register and binding layout must match the C code that loads the kernel and configures surfaces.

## Risks
Jump offsets, message descriptors, and register assumptions are architecture-specific. A mismatch in CURBE layout or surface binding can either fail to clear sensitive state or corrupt the instrumentation buffer.

## Test/Build Signals
Build signals come from successful assembly/generation of the clear kernel artifact. Runtime signals are correct PAVP/cache clear behavior and, when enabled, sane instrumentation counts by EU/thread row.
