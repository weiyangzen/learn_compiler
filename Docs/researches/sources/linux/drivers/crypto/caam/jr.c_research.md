# Research: sources/linux/drivers/crypto/caam/jr.c

## Purpose
This is the classic CAAM Job Ring backend driver. It owns job-ring hardware initialization, enqueue/dequeue mechanics, interrupt/tasklet handling, suspend/resume, ring allocation for algorithm users, and registration of JR-backed CAAM algorithms.

## Important APIs/Data Structures
- Global ring manager: `struct jr_driver_data` with `jr_list` and allocation lock.
- User-facing APIs: `caam_jr_alloc()`, `caam_jr_free()`, `caam_jr_enqueue()`.
- Hardware lifecycle helpers: `caam_reset_hw_jr()`, `caam_jr_init()`, `caam_jr_shutdown()`, `caam_jr_init_hw()`.
- Completion path: `caam_jr_interrupt()` and `caam_jr_dequeue()`.
- Probe/remove/PM hooks: `caam_jr_probe()`, `caam_jr_remove()`, `caam_jr_suspend()`, `caam_jr_resume()`.

## Control Flow
Module init registers the job-ring platform driver. Each JR probe maps its register window, sets DMA mask, creates a crypto engine, resolves the IRQ, initializes hardware rings and bookkeeping, adds itself to the global JR list, then registers the CAAM algorithm families once the first active device appears. Request producers call `caam_jr_alloc()` to borrow the least-loaded JR, submit descriptors through `caam_jr_enqueue()`, and receive callbacks from the tasklet-driven `caam_jr_dequeue()` path after interrupts acknowledge completed outputs. Suspend/remove flush rings, temporarily remove them from the allocatable list, and may tear down the hwrng registration on the parent controller.

## Dependencies
- Internal state/layout from `intern.h`, public controller flag from `ctrl.h`, raw descriptor constants from `desc.h`, and register access via `regs.h`.
- Platform, IRQ, DMA, and crypto-engine kernel subsystems.

## Integration Points
- Supplies the transport used by `caamrng.c`, `caamprng.c`, `key_gen.c`, and many algorithm modules outside this subset.
- Coordinates algorithm registration by calling the Kconfig-gated init/exit helpers from `intern.h`.
- Interacts with the controller parent for PM and RNG lifecycle.

## Risks
- Interrupt error handling currently calls `BUG()` on JR errors, which is aggressive and can crash the system.
- Output matching relies on descriptor DMA addresses; any ordering or mapping bug corrupts completion bookkeeping.
- Remove path warns but does not forcibly revoke users if `tfm_count` is non-zero, leaving crash potential to consumers.

## Test/Build Signals
- Built as a platform driver with PM hooks.
- Probe logs and ring registration success are primary runtime signals.
- Extensive behavior is observable indirectly through all JR-backed CAAM services.
