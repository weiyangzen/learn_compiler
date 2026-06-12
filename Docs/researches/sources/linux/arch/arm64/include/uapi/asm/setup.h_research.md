# Research: sources/linux/arch/arm64/include/uapi/asm/setup.h

## Purpose
- Publishes the maximum ARM64 kernel command-line size to user-space headers.

## Important APIs/data structures
- `COMMAND_LINE_SIZE` is set to 2048.

## Control flow
- Compile-time only; utilities and headers can consume the constant when they need a build-time bound.

## Dependencies
- Includes `linux/types.h` but otherwise stands alone.

## Integration points
- Part of the shared boot-parameter ABI contract between kernel headers and user-space tooling.

## Risks
- Any mismatch with actual kernel command-line handling can create off-by-limit bugs in consumers.

## Test/build signals
- Mostly visible through headers install and userspace tooling compatibility.
