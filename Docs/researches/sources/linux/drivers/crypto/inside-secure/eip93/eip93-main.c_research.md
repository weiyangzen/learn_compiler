# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-main.c

## Purpose
- Implements the top-level EIP93 platform driver: hardware discovery, ring allocation, interrupt handling, algorithm registration, and teardown.
- Acts as the coordination layer that binds per-algorithm frontends to one hardware descriptor engine and one result-dispatch path.

## Important APIs/Data Structures
- `eip93_algs[]` is the complete algorithm inventory pulled from the AES, DES, hash, and AEAD implementation units.
- `eip93_register_algs()` and `eip93_unregister_algs()` gate registration based on hardware capability bits and publish supported transforms to the Linux Crypto API.
- `eip93_handle_result_descriptor()` drains the result ring, waits until hardware ownership bits flip, extracts error flags and async request IDs, and dispatches the request to the correct algorithm-specific completion helper.
- `eip93_desc_init()` allocates coherent command and result rings, programs their base DMA addresses into hardware, and writes the ring size register.
- `eip93_crypto_probe()` is the device entry point: allocate state, map registers, request IRQ, create rings and locks, initialize the engine, enable interrupts, and register algorithms.

## Control Flow
- Probe allocates `struct eip93_device` and `struct eip93_ring`, maps MMIO registers, requests the platform IRQ, initializes coherent CDR/RDR rings, sets up the completion tasklet, and reads the packet-engine option bits.
- `eip93_initialize()` resets the packet engine and rings, enables only the clocks required by the advertised algorithm bits, clears interrupts, and programs descriptor thresholding for auto-ring mode.
- When a request frontend calls into `eip93-common.c`, descriptors are written into the coherent rings and hardware is kicked by incrementing `EIP93_REG_PE_CD_COUNT`.
- The interrupt handler only reacts to `EIP93_INT_RDR_THRESH`; it disables that interrupt and schedules a tasklet so result-drain work runs outside hard IRQ context.
- The tasklet calls `eip93_handle_result_descriptor()`, which collects descriptors until it sees one marked `EIP93_DESC_LAST`, resolves the async request through the IDR, translates error bits, and calls the skcipher, AEAD, or hash completion routine.

## Dependencies
- Depends on Linux platform-driver, IRQ, DMA, tasklet, clock, and Crypto API infrastructure.
- Includes all EIP93 algorithm declaration headers plus the common and register headers, so it is the compile-time point where the entire EIP93 subdriver is assembled.
- Relies on `eip93-common.c` ring helpers and on the algorithm frontend callbacks to own request-specific DMA cleanup.

## Integration Points
- Consumes `struct eip93_alg_template` objects from `eip93-cipher.c`, `eip93-aead.c`, and `eip93-hash.c`.
- Exports a platform driver named `inside-secure-eip93` with OF matches for several Safexcel-integrated EIP93 variants.
- The async IDR in `struct eip93_ring` is the glue between hardware descriptors and high-level Crypto API requests.

## Risks
- Result draining assumes every logical request eventually emits exactly one descriptor tagged with `EIP93_DESC_LAST`; a missing final flag would stall async completion and leak the IDR entry.
- `eip93_register_algs()` mutates AES template `max_keysize` fields in-place based on probed capabilities; because the templates are global objects, that state is shared across all instances of the driver.
- The interrupt path disables RDR threshold interrupts before tasklet processing and re-enables them only when no descriptors are left; bugs in the drain loop could leave completions permanently masked.
- The driver uses tasklets, which are legacy bottom halves and may complicate future refactoring toward modern threaded completion models.

## Test/Build Signals
- Build-time signals include `module_platform_driver(eip93_crypto_driver)` and `MODULE_DEVICE_TABLE(of, ...)`, which confirm platform-driver integration rather than a library-style component.
- Probe logs the detected EIP revision and packet-engine option registers, which is the main runtime hardware-identification signal.
- Successful registration of supported algorithms and receipt of `RDR_THRESH` interrupts are the core runtime indicators that the driver initialized correctly.
