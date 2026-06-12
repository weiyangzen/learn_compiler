# Research: sources/linux/drivers/gpu/drm/tyr/regs.rs

## Purpose
Defines typed register accessors and register constants for the Tyr Mali CSF GPU driver.

## Important APIs and Data Structures
`Register<const OFFSET: usize>` provides `read()` and `write()` methods using a bound device and devres MMIO mapping. Constants cover GPU identity, feature, interrupt, command, L2 power, MCU, job IRQ, and MMU IRQ registers, plus bit masks such as reset completion and command encodings.

## Control Flow
Callers use zero-sized `Register` constants to read or write fixed offsets. The methods perform checked MMIO access through Rust kernel IO memory APIs and return kernel `Result` values.

## Dependencies
Depends on Rust kernel bit helpers, device binding, devres, IO memory, and the local `IoMem` alias from `driver.rs`.

## Integration Points
`driver.rs` uses interrupt and command registers during reset. `gpu.rs` uses identity, feature, and L2 power registers during probe.

## Risks
Incorrect offsets or bit masks can cause hardware misconfiguration. The generic const-offset style is concise but gives no semantic validation beyond type-level offset binding.

## Test and Build Signals
Build success validates const definitions and typed API use. Runtime signals are successful reset, GPU info discovery, and L2 power transitions through callers.
