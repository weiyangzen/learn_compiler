# Research: sources/linux/lib/raid/xor/s390/xor_arch.h

## Purpose

Defines the s390 XOR architecture policy: always use the `xc` implementation.

## Important APIs and Data Structures

- Declares `xor_block_xc`.
- `arch_xor_init()` calls `xor_force(&xor_block_xc)`.

## Control Flow

- No benchmarking or fallback registration is performed.
- The forced template becomes the static-call target during XOR core initialization.

## Dependencies

- Included by `xor-core.c` under `CONFIG_XOR_BLOCKS_ARCH`.
- Depends on `xor.c` providing `xor_block_xc`.

## Integration Points

- Integrates s390 hardware XOR with the common RAID XOR API.
- Keeps selection policy minimal because `xc` is the expected best primitive.

## Risks

- Forcing removes runtime fallback if the `xc` implementation regresses.
- Header inclusion in `xor-core.c` means it must remain self-contained.

## Test and Build Signals

- Build signal is s390 XOR object linkage.
- Runtime signal is the core message automatically using `xc`.
