# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_core.c

## Purpose
`ras_core.c` is the top-level lifecycle and service facade for this AMD GPU RAS core slice. It creates/destroys `ras_core_context`, wires platform callbacks from `ras_core_config`, initializes software and hardware submodules, routes public RAS helper calls, and arbitrates whether bad-page storage is firmware-backed or I2C EEPROM-backed.

## Important APIs/Data Structures
Key exports include `ras_core_create/destroy`, `ras_core_sw_init/fini`, `ras_core_hw_init/fini`, `ras_core_event_notify`, GPU memory helpers, reset-lock wrappers, timestamp conversion, seqno FIFO helpers, ECC query/update APIs, NPS address conversion, and status accessors. It uses two `kfifo` queues for poison creation/consumption sequence numbers, `ras_block_name[]` for block names, and `ras_core_context` members for UMC, PSP, MP1, NBIO, GFX, EEPROM, firmware EEPROM, log ring, and process state.

## Control Flow
Software init allocates seqno FIFOs and initializes ACA, UMC, command, log ring, and PSP. Hardware init selects EEPROM support, initializes PSP, ACA, MP1, NBIO, UMC, GFX, detects firmware EEPROM support, initializes the selected storage backend, recovers saved bad pages, checks storage status, then starts RAS processing. Error paths unwind in reverse order. Hardware fini clears `is_initialized` and tears modules down in reverse.

## Dependencies
The file depends on `ras.h`, `ras_core_status.h`, kernel FIFO/spinlock helpers, and the listed module APIs in PSP, MP1, NBIO, UMC, GFX, EEPROM, firmware EEPROM, process, and log ring code.

## Integration Points
It is the central integration point for system callbacks (`sys_fn`), RAS notifiers, GPU reset lock operations, bad page recovery, ECC aggregation, memory allocation callbacks, and NPS translation dispatch.

## Risks
Partial init failures before later allocations can leave earlier resources allocated unless all paths unwind correctly. The firmware-vs-I2C EEPROM split must stay consistent or recovery may read from one backend and sync another. Seqno fallback silently generates new sequence numbers if FIFOs are empty, which can hide missing producer events.

## Test/Build Signals
Build coverage should verify every referenced submodule symbol is linked and that `RAS_CORE_NOT_SUPPORTED` negative returns compile as intended. Runtime tests should exercise successful init/fini, each init failure label, firmware EEPROM and I2C EEPROM paths, reset-lock wrappers, and recovery after nonzero stored records.
