# Research: sources/linux/net/smc/smc_ism.h

## Purpose

`smc_ism.h` defines the SMC-D ISM device interface used by core SMC code. It declares SMC-D device list structures, VLAN tracking structures, DMB and event APIs, SMC-D capability helpers, and GID conversion helpers between DIBS UUIDs and SMC-D GID fields.

## Important APIs/data structures

- `struct smcd_dev_list` is a mutex-protected list of SMC-D devices.
- `struct smc_ism_vlanid` tracks VLAN ids registered with an ISM device and their refcounts.
- `struct smc_ism_seid` describes the SMC-Dv2 system EID layout used by s390 construction.
- Public APIs cover can-talk checks, connection mapping, VLAN get/put, DMB register/unregister/attach/detach, shutdown signaling, system EID and CHID queries, v2 capability, lifecycle init/exit, and netlink dumping.
- Inline helpers include `smc_ism_write()`, `__smc_ism_is_emulated()`, `smc_ism_is_emulated()`, `smc_ism_is_loopback()`, `copy_to_smcdgid()`, and `copy_to_dibsgid()`.

## Control flow

The header provides helper logic for common SMC-D operations. `smc_ism_write()` delegates data movement to the DIBS `move_data` operation and normalizes positive returns to zero. Emulated and loopback detection classify devices by CHID/fabric id. GID conversion helpers translate between the byte-oriented DIBS UUID representation and the host-order two-part `struct smcd_gid`.

## Dependencies

The header includes Linux UIO/types/mutex headers, `linux/dibs.h`, and `smc.h`. It relies on DIBS device operations being present in `struct smcd_dev->dibs`.

## Integration points

- Implemented by `smc_ism.c`.
- Used by `smc_core.c` for SMC-D connection, link-group, buffer, VLAN, and shutdown handling.
- Used by `smc_diag.c` for diagnostic GID reporting.
- Used by netlink code to dump SMC-D devices.

## Risks

- Inline helpers dereference DIBS operation pointers; callers must ensure the specific operation exists unless the helper checks it.
- Endianness-sensitive GID conversion must remain consistent with CLC, diagnostic, and DIBS expectations.
- Emulated CHID handling reserves the `0xFF00` to `0xFFFF` range and affects peer matching logic.

## Test/build signals

- Compile with DIBS definitions available.
- Tests should validate GID round trips through `copy_to_smcdgid()` and `copy_to_dibsgid()`.
- Runtime behavior should verify loopback/emulated detection and write error propagation from DIBS operations.
