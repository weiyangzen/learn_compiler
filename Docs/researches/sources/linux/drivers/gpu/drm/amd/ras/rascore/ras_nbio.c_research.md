# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_nbio.c

## Purpose
`ras_nbio.c` is the generic NBIO RAS adapter. It selects version-specific NBIO operations, enables/disables NBIO RAS interrupt sources through platform callbacks, and handles NBIO interrupt error dispatch.

## Important APIs/Data Structures
Public APIs are `ras_nbio_hw_init()`, `ras_nbio_hw_fini()`, and `ras_nbio_handle_irq_error()`. `struct ras_nbio` stores the configured IP version, selected `ras_nbio_ip_func`, and platform `ras_nbio_sys_func`. Supported IP versions are NBIO 7.9.0 and 7.9.1.

## Control Flow
Hardware init copies the IP version and system callbacks, selects `ras_nbio_v7_9`, and enables controller and ATHUB error event interrupts when callbacks exist. Fini disables the same interrupts. IRQ handling calls the versioned controller and ATHUB handlers if present and returns true.

## Dependencies
It depends on `ras.h`, `ras_nbio.h`, and `ras_nbio_v7_9.h`.

## Integration Points
`ras_core_hw_init()` initializes NBIO before UMC. `ras_core_handle_nbio_irq()` delegates to this file. UMC asks `ras_core_get_curr_nps_mode()`, which reads the NBIO versioned `get_memory_partition_mode` callback selected here.

## Risks
Missing NBIO system callbacks fail hardware init. IRQ handler ignores return codes from versioned handlers and always returns true, so caller-visible error reporting is limited. Unsupported IP versions abort core hardware init.

## Test/Build Signals
Tests should cover interrupt enable/disable callback calls, unsupported IP versions, missing callbacks, and propagation expectations for fatal ATHUB handling. Build should verify `ras_nbio_v7_9` linkage.
