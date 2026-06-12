# Research: sources/linux/arch/s390/boot/decompressor.h

## Purpose
This header is the minimal public interface for the boot decompressor layer. It intentionally exposes only the services that startup code needs when the kernel image is actually compressed.

## Important APIs/Data Structures
Its API surface is small: mem_safe_offset reports a non-overlapping staging start, and deploy_kernel writes the decompressed image to a chosen destination. Both declarations are suppressed for CONFIG_KERNEL_UNCOMPRESSED, making the header part of the compile-time split between compressed and uncompressed boot flows.

## Control Flow
There is no runtime logic in the header. Control is compile-time: the preprocessor decides whether callers should see decompressor entry points at all.

## Dependencies
The file depends only on CONFIG_KERNEL_UNCOMPRESSED and the implementation in decompressor.c or the uncompressed substitutes in startup.c.

## Integration Points
startup.c includes this header and provides its own same-named static implementations under CONFIG_KERNEL_UNCOMPRESSED, so the declaration boundary has to stay consistent with both boot modes.

## Risks
The main risk is interface drift between the header and the two possible implementations. Because the surface is tiny, even a signature change will have immediate compile impact, but semantic mismatches between compressed and uncompressed paths are still possible.

## Test/Build Signals
This file is validated indirectly by compiling both compressed and uncompressed boot configurations. Successful startup in either mode confirms that the declaration gating matches the intended implementation path.
