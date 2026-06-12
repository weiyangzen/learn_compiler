# Research: sources/linux/drivers/gpu/nova-core/falcon/hal.rs

## Purpose
This file defines the Falcon hardware abstraction layer interface and dispatches chipset families to concrete HAL implementations.

## Important APIs and Data Structures
`LoadMethod` selects PIO or DMA firmware loading. `FalconHal<E>` defines operations for core selection, signature fuse version lookup, BROM programming, RISC-V active checks, memory-scrub wait, engine reset, and preferred load method. `falcon_hal()` returns a boxed trait object for a given `Chipset` and `FalconEngine`.

## Control Flow
Callers request a HAL during `Falcon::new()`. Turing chipsets map to `tu102::Tu102`; GA102-family Ampere and Ada chipsets map to `ga102::Ga102`; unsupported cases return `ENOTSUPP`. Runtime Falcon operations invoke the trait object methods rather than matching chipsets repeatedly.

## Dependencies
The file depends on `Chipset`, Falcon engine/generic types, BAR0, and concrete `ga102` and `tu102` modules. Heap allocation is used because the trait is generic over engine type and stored as a trait object.

## Integration Points
This is the boundary between generic Falcon firmware loading code and architecture-specific register behavior. `Falcon::load()` uses `load_method()` to choose PIO or DMA, while secure firmware loaders rely on `signature_reg_fuse_version()` and `program_brom()`.

## Risks
Chipset dispatch must stay aligned with GPU generation behavior. GA100 is not handled here, so constructing Falcon instances for GA100 through this path returns `ENOTSUPP` unless covered elsewhere. A wrong load method can make firmware loading impossible because newer chips mask PIO registers from the CPU.

## Test/Build Signals
Build signals include successful trait object creation for each supported engine/chipset combination. Runtime signals include correct PIO selection on Turing, DMA selection on GA102+, valid BROM programming, and reset/scrub polling without timeouts.
