# Research: sources/linux/drivers/gpu/drm/i915/gt/shaders/clear_kernel/ivb.asm

## Purpose
This Ivy Bridge clear kernel performs the same PAVP buffer clear role as the Haswell variant: clear GRF state with a chosen value and issue zero media-block writes to clear render/cache-visible data.

## Important APIs/Data Structures
The shader consumes the documented CURBE fields for block offset, clear word, delay count, instrumentation enable, and topology. BTI 0 is the cache-clearing 2D surface and BTI 1 is the instrumentation histogram surface.

## Control Flow
The program loads the clear word, increments the delay counter, skips instrumentation when disabled, computes row and column positions from `sr0`, reads and increments a histogram cell, delays with a short branch loop, writes two zero 16x16 media blocks, then clears GRFs through indirect addressing before sending EOT.

## Dependencies
It depends on IVB-compatible EU syntax, media block message descriptors, the documented state-register bit layout, and driver-side binding/CURBE setup.

## Integration Points
The assembly feeds the generated Ivy Bridge clear-kernel object used by the i915 GT shader clear machinery. It is coupled to surface state allocation and launch code outside this file.

## Risks
The file uses hard-coded branch distances and send descriptors. Architecture drift or incorrect regeneration can silently break clear coverage. Instrumentation assumes a maximum EU/thread layout from the comments.

## Test/Build Signals
Build signal is successful shader assembly into the generated kernel. Runtime signal is that the clear kernel completes, terminates its thread, and optionally records per-thread instrumentation without overwriting outside the buffer.
