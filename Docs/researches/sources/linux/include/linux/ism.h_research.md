# Research: sources/linux/include/linux/ism.h

## Purpose
This header defines the Internal Shared Memory device/client interface used by the ISM module.

## Important APIs and Data Structures
Constants are `MAX_CLIENTS` and `ISM_NR_DMBS`. `struct ism_dev` holds locks, list linkage, DIBS and PCI device pointers, shared buffer area and DMA address, bitmap, per-client private pointers, event queue state, and subscriber array. `struct ism_event` carries event metadata. `struct ism_client` defines a client name, event callback, and private ID. APIs include `ism_register_client()`, `ism_unregister_client()`, `ism_get_priv()`, `ism_set_priv()`, and `ism_get_smcd_ops()`.

## Control Flow
Clients register to receive ISM events, store per-device private data indexed by assigned client ID, handle events through `handle_event()`, and unregister when done.

## Dependencies
The header depends on workqueue-related kernel includes plus spinlocks, lists, PCI, DMA, bitmap, and SMCD operation types from surrounding ISM users.

## Integration Points
It integrates ISM hardware devices with multiple kernel clients and exposes SMCD operations for SMC-D networking paths.

## Risks
Client private storage is indexed by `client->id`; invalid or stale IDs can corrupt another client's state. Device and command locks must be respected by implementation code to avoid event and command races.

## Test/Build Signals
Tests should cover client registration limits, event dispatch, per-client private data get/set, unregister cleanup, shared buffer bitmap allocation behavior, and SMCD ops availability.
