# Research: sources/linux/drivers/misc/mei/hbm.c

## Purpose
`hbm.c` implements the MEI Host Bus Message protocol engine. It negotiates the HBM version with firmware, enables optional protocol features, enumerates firmware clients, tracks client properties, and handles HBM control traffic such as connect, disconnect, flow control, notification, DMA setup, client DMA map/unmap, dynamic client add, and power-gating messages.

## Important APIs/Data Structures
Exported entry points include `mei_hbm_start_req()`, `mei_hbm_start_wait()`, `mei_hbm_dispatch()`, `mei_hbm_reset()`, `mei_hbm_idle()`, `mei_hbm_cl_connect_req()`, `mei_hbm_cl_disconnect_req()`, `mei_hbm_cl_disconnect_rsp()`, `mei_hbm_cl_flow_control_req()`, `mei_hbm_cl_notify_req()`, `mei_hbm_cl_dma_map_req()`, `mei_hbm_cl_dma_unmap_req()`, `mei_hbm_pg()`, and `mei_hbm_pg_resume()`. The file manipulates `struct mei_device` fields such as `hbm_state`, `version`, `hbm_f_*_supported`, `init_clients_timer`, `me_clients_map`, `ctrl_rd_list`, `file_list`, `wait_hbm_start`, and `wait_pg`. It builds protocol payloads defined in `hw.h`, including `hbm_host_version_request`, `hbm_capability_request`, `hbm_dma_setup_request`, `hbm_host_enum_request`, `hbm_props_request`, `hbm_client_connect_request`, `hbm_flow_control`, and notification/client-DMA command structures.

## Control Flow
Startup begins with `mei_hbm_start_req()`, which resets ME client bookkeeping, sends `HOST_START_REQ_CMD`, sets `MEI_HBM_STARTING`, and arms the stall timer. `mei_hbm_dispatch()` receives HBM packets from the interrupt read path and advances the state machine: start response, optional capability negotiation, optional DMA ring setup, client enumeration, and per-client property queries. Once all properties are collected, `mei_host_client_init()` completes client initialization. After startup, the dispatcher routes client responses to callbacks in `ctrl_rd_list`, grants flow-control credits, updates notify and client-DMA state, processes firmware disconnect and dynamic-client requests, and handles power-gating responses.

## Dependencies
This file depends on `mei_dev.h` for the device object and queues, `hbm.h` for public HBM state/API declarations, `client.h` for client lookup and callback helpers, and `hw.h` for all HBM wire structures and command IDs. It calls hardware-neutral helpers such as `mei_write_message()`, `mei_read_slots()`, `mei_dma_ring_reset()`, `mei_dmam_ring_alloc()`, `mei_dmam_ring_free()`, and runtime PM helpers through `pm_request_resume()`.

## Integration Points
`init.c` invokes `mei_hbm_start_req()` and waits with `mei_hbm_start_wait()` during reset/start. `interrupt.c` calls `mei_hbm_dispatch()` when a received MEI header targets host and ME address zero. Client code queues HBM control operations that are eventually written through these APIs. Hardware backends provide the actual write/read slots through `mei_hw_ops`.

## Risks
The dispatcher is strict about `dev_state` and `hbm_state`; unexpected firmware ordering returns `-EPROTO` and usually triggers reset. `BUG_ON(hdr->length >= sizeof(dev->rd_msg_buf))` assumes the read path validated sizes. Feature flags depend on negotiated version and optional capabilities, so regressions can silently disable DMA rings, vtags, GSC headers, or client DMA. Callback matching for DMA map/unmap currently searches pending operations rather than matching an explicit client address in the response.

## Test/Build Signals
Build coverage comes from the MEI core object that includes `hbm.c`. Runtime signals include successful `hbm_ver` sysfs values, completion of client enumeration, absence of HBM stall timer resets, successful client connect/disconnect ioctls, and DMA/notification paths completing callbacks. Error paths log version mismatch, state mismatch, DMA setup rejection, or init-client timeout.
