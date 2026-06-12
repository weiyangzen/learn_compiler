# Research: sources/linux/arch/arm64/include/uapi/asm/param.h

## Purpose
- Publishes a key ARM64 process parameter: the executable page size.

## Important APIs/data structures
- `EXEC_PAGESIZE` is fixed at 65536 before the generic parameter header is included.

## Control flow
- Compile-time only; userspace libraries and utilities consult this constant when they need the architecture's executable page granule.

## Dependencies
- Depends on `asm-generic/param.h` for the remainder of the shared parameter constants.

## Integration points
- Part of the public ABI consumed by libc and low-level tooling.

## Risks
- This value influences alignment and loader assumptions, so changing it would have broad ABI consequences.

## Test/build signals
- Headers-install and architecture ABI tests are the relevant signals.
