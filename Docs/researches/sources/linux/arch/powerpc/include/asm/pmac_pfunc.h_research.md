# Research: sources/linux/arch/powerpc/include/asm/pmac_pfunc.h

## Purpose
Defines the PowerMac platform-function framework that parses firmware-described command blobs and dispatches them through driver-provided handlers for GPIO, register, I2C, config-space, delay, and interrupt operations.

## Important APIs/data structures
Key data structures are `struct pmf_args`, `struct pmf_handlers`, `struct pmf_function`, and `struct pmf_irq_client`. The public API centers on driver registration (`pmf_register_driver()`/`pmf_unregister_driver()`), interrupt client registration, bulk dispatch via `pmf_do_functions()`, higher-level `pmf_call_function()`, low-latency lookup and refcounting with `pmf_find_function()`, `pmf_get_function()`, `pmf_put_function()`, and direct execution via `pmf_call_one()`.

## Control flow
A capable driver registers handlers for one device node, causing the core to associate tokenized platform-function blobs with that driver. Execution starts with `begin()`, invokes one or more operation callbacks according to the blob contents and flags, then ends with `end()`. Interrupt-capable functions enable hardware when the first `pmf_irq_client` registers and disable it when the last one unregisters.

## Dependencies
The header depends on Linux types, lists, modules, krefs, and OF `device_node` consumers provided by includers. It assumes an out-of-line parser/core that understands Apple platform-function blobs and enforces locking around handler entry points.

## Integration points
PowerMac GPIO, register, and low-level I2C drivers implement `pmf_handlers` and use this header as the contract between OF firmware descriptions and executable platform actions. The explicit suspend/resume hooks show that power-management code also coordinates with the same subsystem.

## Risks
`pmf_args` relies on a convention that pointer arguments reference `u32`, so misinterpreting width or count can corrupt calls without type-system help. Several callbacks run under core-managed locks or from IRQ-related contexts, and the header explicitly warns against re-entering PMF APIs from IRQ callbacks or performing nested PMF registrations in `irq_enable()`/`irq_disable()`.

## Test/build signals
Build coverage is strong because many handlers and callers depend on these declarations and structure layouts. Runtime validation requires successful registration, correct parsing and dispatch of firmware functions, on-demand lookup behavior, proper interrupt enable/disable transitions, and suspend/resume stability on supported Apple systems.
