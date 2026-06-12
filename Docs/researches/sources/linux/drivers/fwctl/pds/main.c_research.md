# Research: sources/linux/drivers/fwctl/pds/main.c

## Purpose
- Implements a fwctl provider for AMD/Pensando DSC firmware-control RPCs.
- Discovers firmware endpoints and operations through admin queue queries, validates user RPCs against those capabilities, and dispatches requests through indirect DMA buffers.

## Important APIs/Data Structures
- `struct pdsfc_uctx` carries per-open capability bits.
- `struct pdsfc_rpc_endpoint_info` caches endpoint id, operations DMA buffer, and a mutex for lazy operation discovery.
- `struct pdsfc_dev` embeds `fwctl_device`, stores the pds auxiliary device, firmware capabilities, identify data, endpoint list, and per-endpoint cache.
- `pdsfc_identify()`, `pdsfc_init_endpoints()`, `pdsfc_get_operations()`, `pdsfc_validate_rpc()`, and `pdsfc_fw_rpc()` implement discovery, authorization, and execution.

## Control Flow
- Probe allocates the fwctl device, identifies firmware limits, queries endpoint list, initializes endpoint locks, sets capability bits, and registers with fwctl.
- Info returns context capabilities to userspace.
- RPC validation checks request/response lengths against identify limits, finds the endpoint, lazily queries and caches supported operations, translates firmware operation attributes to fwctl scopes, and enforces scope.
- RPC execution copies user payloads, maps request and response DMA buffers, submits `PDS_FWCTL_CMD_RPC` through `pds_client_adminq_cmd()`, copies response payload back, and returns firmware retval in the ioctl payload.
- Remove unregisters from fwctl, frees cached operation buffers, frees endpoint data, and drops the fwctl reference.

## Dependencies
- Depends on pds core admin queue APIs, pds auxiliary-bus types, DMA mapping/coherent allocation, fwctl core, and pds/fwctl UAPI structures.
- Uses endpoint and operation schemas defined by pds firmware headers.

## Integration Points
- Binds to auxiliary device name `PDS_CORE_DRV_NAME "." PDS_DEV_TYPE_FWCTL_STR`.
- Bridges pds firmware endpoint/operation discovery into fwctl's generic RPC scope model.
- Reports device type `FWCTL_DEVICE_TYPE_PDS`.

## Risks
- Operation caching is per endpoint and protected by a mutex; stale firmware capability data after reset could authorize the wrong operation set.
- DMA mapping and user copy cleanup has several error paths that must keep buffers and mappings balanced.
- `pdsfc_info()` allocates info but does not set `*length` in this source, which can affect core zero-padding and returned size semantics.

## Test/Build Signals
- Build success checks pds adminq, DMA, and FWCTL namespace integration.
- Runtime signals include identify/query adminq success, endpoint operation cache population, rejection of invalid endpoints or oversized payloads, and successful indirect request/response DMA flow.
