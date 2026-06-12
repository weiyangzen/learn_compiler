# Research: sources/linux/drivers/net/ethernet/sfc/siena/mcdi.h

## Purpose

This header defines the Siena MCDI public interface shared by the driver. It declares protocol state, MCDI-backed per-NIC storage, MCDI buffer access macros, capability helpers, RPC/event entry points, hardware monitor hooks, NVRAM/MTD hooks, and higher-level command wrappers used by other Siena source files.

## Important APIs/Data Structures

- `enum efx_mcdi_state` models the single-flight request state machine: quiescent, running sync, running async, waiting for proxy authorization, or completed but not yet consumed.
- `enum efx_mcdi_mode` selects completion behavior: polling, events, or fail-fast after MCDI timeouts.
- `struct efx_mcdi_iface` stores the transport state: owning `efx_nic`, state, mode, wait queues, sequence number, response metadata, async queue and timer, optional logging buffer, and proxy response state.
- `struct efx_mcdi_mon` stores hardware monitor state under `CONFIG_SFC_SIENA_MCDI_MON`, including a DMA sensor buffer, update mutex, hwmon device, sysfs attributes, and attribute groups.
- `struct efx_mcdi_mtd_partition` extends the driver's MTD partition object with NVRAM type, firmware subtype, and update-session state.
- `struct efx_mcdi_data` combines `iface`, optional `hwmon`, and function flags returned by `MC_CMD_DRV_ATTACH`.
- `efx_mcdi()` and `efx_mcdi_mon()` are inline accessors from `struct efx_nic` to the nested MCDI state.

## Control Flow

- The header's function declarations describe the lifecycle sequence: initialize MCDI state, issue RPCs or async RPCs, switch between poll and event modes as event queues come and go, flush async work before shutdown, detach from firmware, then free the MCDI context.
- Buffer macros create dword-padded command buffers, access fixed fields by generated protocol offsets, populate dword/qword fields, and index variable arrays. The macros enforce expected field lengths and alignment with `BUILD_BUG_ON_ZERO`.
- Event helpers such as `MCDI_EVENT_FIELD()` and the declared `efx_siena_mcdi_process_event()` form the boundary between event queue decoding and MCDI event dispatch.
- Capability helpers map protocol capability names to bit positions and call the NIC type's `check_caps()` operation, hiding the offset details from call sites.
- Conditional declarations provide real hwmon and MTD operations only when the matching Kconfig options are enabled, otherwise the hwmon probe/remove hooks compile to no-ops.

## Dependencies

- The declarations depend on protocol constants from `mcdi_pcol.h` and bitfield access helpers such as `EFX_POPULATE_DWORD_*`, `EFX_DWORD_FIELD`, and `EFX_EXTRACT_DWORD`.
- Core types come from the Siena driver and kernel headers: `struct efx_nic`, `struct efx_buffer`, `struct efx_mtd_partition`, `struct efx_channel`, `efx_dword_t`, `efx_qword_t`, wait queues, spinlocks, timers, mutexes, device attributes, and MTD types.
- The macro layer assumes MCDI request/response structures use generated `MC_CMD_*_OFST`, `_LEN`, `_LBN`, `_WIDTH`, and `_MAXNUM` symbols.
- Compile-time feature switches include `CONFIG_SFC_SIENA_MCDI_MON` and `CONFIG_SFC_SIENA_MTD`; logging fields depend on `CONFIG_SFC_SIENA_MCDI_LOGGING` in the corresponding implementation.

## Integration Points

- `mcdi.c` implements most declarations in this header, including RPC transport, event handling, reset helpers, WOL, NVRAM, and MTD operations.
- `mcdi_mon.c` implements `efx_siena_mcdi_sensor_event()`, plus hwmon probe/remove when enabled, and uses `struct efx_mcdi_mon` through `efx_mcdi_mon()`.
- Port, MAC, ethtool, NIC, self-test, MTD, and reset code use the exported command helpers to interact with firmware without duplicating MCDI packet formatting.
- The `MCDI_DECLARE_BUF` and field access macros are the main integration contract between C command wrappers and generated protocol layout constants.
- `efx_has_cap()` ties MCDI capability discovery to `efx->type->check_caps`, allowing higher-level code to query firmware feature bits by symbolic name.

## Risks

- The buffer macros use casts and generated offsets, so callers must pass correctly sized MCDI buffers and lengths. A wrong protocol field name or undersized buffer can become memory corruption despite compile-time alignment checks.
- `MCDI_VAR_ARRAY_LEN()` subtracts a field offset from a supplied length; callers must only use it after validating that the response is at least the fixed minimum length.
- State and mode enums are shared concurrency contracts with `mcdi.c`. Adding states or changing meanings requires auditing wait conditions, `cmpxchg` transitions, and event/timeout paths.
- Conditional no-op hwmon functions mean code can compile without monitoring support; callers must not assume a device exists unless the feature is configured and probe succeeds.
- `struct efx_mcdi_iface` exposes synchronization fields to the implementation; lock ordering and atomic-context restrictions are not enforced by the type system.

## Test/Build Signals

- Build signals include successful compilation of all users of `MCDI_*` macros, which catches many protocol offset, field length, and alignment mismatches through `BUILD_BUG_ON_ZERO`.
- Configuration coverage should include builds with and without `CONFIG_SFC_SIENA_MCDI_MON` and `CONFIG_SFC_SIENA_MTD` to verify real declarations and inline no-op branches.
- Runtime signals include successful command wrappers using dword, qword, array, and variable-array macros against firmware responses of expected lengths.
- Capability users should be checked against firmware versions that do and do not advertise the queried capability bits.
