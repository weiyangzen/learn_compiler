# Research: sources/linux/drivers/dma-buf/selftests.h

## Purpose
Acts as the single source of truth for the DMA-BUF top-level selftest list. It is a macro include file rather than a normal header.

## Important APIs/data structures
- `selftest(sanitycheck, __sanitycheck__)`
- `selftest(dma_fence, dma_fence)`
- `selftest(dma_fence_chain, dma_fence_chain)`
- `selftest(dma_fence_unwrap, dma_fence_unwrap)`
- `selftest(dma_resv, dma_resv)`

## Control flow
No runtime behavior exists. Other files include this header under different `selftest(...)` macro definitions to generate enums, tables, prototypes, and module parameters consistently.

## Dependencies
- Consumers must define the `selftest(name, func)` macro before inclusion.

## Integration points
- Used by `selftest.c` and `selftest.h`.
- Controls top-level test ordering, which the harness preserves when executing tests.

## Risks
- Because the file is macro-driven, accidental direct inclusion without a macro definition would be meaningless.
- Order matters for execution, and the comment explicitly requires `sanitycheck` to stay first.

## Test/build signals
- Build signal: adding/removing entries here automatically changes multiple generated structures in the harness.
- Runtime signal: execution order in logs should match the order in this file.
