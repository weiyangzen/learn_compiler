# Research: sources/linux/drivers/crypto/aspeed/aspeed-hace.c

## Purpose
Provides the platform-level Aspeed HACE driver that discovers the accelerator, allocates shared engines and DMA buffers, wires the interrupt/tasklet completion path, and delegates algorithm registration to the hash and symmetric-crypto submodules.

## Important APIs/Data Structures
- `struct aspeed_hace_dev` from `aspeed-hace.h`: the top-level device object carrying MMIO base, device pointer, IRQ, clock, hardware version, and separate crypto-engine state for hash and cipher operations.
- `aspeed_hace_irq()`: shared interrupt handler that reads and acks `ASPEED_HACE_STS`, then dispatches completion work to the hash or crypto tasklet depending on status bits.
- `aspeed_hace_crypto_done_task()` and `aspeed_hace_hash_done_task()`: tasklet shims that call the current resume callback stored by each engine.
- `aspeed_hace_register()` / `aspeed_hace_unregister()`: conditionally register or unregister hash and cipher algorithms based on Kconfig.
- `aspeed_hace_probe()` / `aspeed_hace_remove()`: lifecycle entry points for resource allocation and teardown.

## Control Flow
Probe allocates `struct aspeed_hace_dev`, reads the SoC version from OF match data, maps registers, requests the shared IRQ, enables the clock, creates two crypto-engine instances, starts them, initializes one tasklet per engine, and allocates coherent DMA buffers for hash input, cipher context, cipher input, and AST2600-only destination sg descriptors. After resources are live, it calls into the hash and crypto submodules to register algorithms. At runtime, the device-level IRQ handler acknowledges status bits and schedules the relevant tasklet only when that engine is marked busy. Removal unregisters algorithms, exits both crypto engines, kills tasklets, and disables the clock.

## Dependencies
- `aspeed-hace.h` for register offsets, status bits, device structs, and algorithm registration prototypes.
- Linux platform, clock, DMA-coherent, interrupt, and crypto-engine subsystems.
- The companion implementation files `aspeed-hace-hash.c` and `aspeed-hace-crypto.c`.
- Device tree compatible strings `aspeed,ast2500-hace` and `aspeed,ast2600-hace`.

## Integration Points
- Serves as the sole probe/remove owner for the HACE hardware block while delegating algorithm details to sibling source files.
- Exposes a shared IRQ/tasklet completion model that both the hash and cipher modules rely on by storing engine-specific `resume` callbacks.
- Version selection (`AST2500_VERSION` vs `AST2600_VERSION`) controls which features downstream modules may advertise or how they prepare DMA.

## Risks
- The remove path exits the hash engine before the crypto engine regardless of pending work; if teardown occurs while requests are active, submodule state could be left mid-flight.
- Probe allocates several coherent buffers and engines across multiple failure points, so future changes need to preserve the current unwind ordering.
- Incorrect OF match data would misclassify the hardware generation, cascading into wrong algorithm registration or DMA behavior in the submodules.

## Test/Build Signals
- Build signals are successful compilation against platform driver, clock, IRQ, DMA, and crypto-engine APIs.
- Runtime signals include the probe log `Aspeed Crypto Accelerator successfully registered`, correct `/proc/crypto` entries from the delegated modules, and interrupts that schedule the right tasklet without `no active requests` warnings.
