# Research: sources/linux/drivers/firmware/stratix10-svc.c

## Purpose
This is the Intel Stratix10/Agilex service-layer transport driver. It multiplexes kernel clients onto secure firmware services through SMC/HVC calls, provides shared-memory allocation for payloads, owns per-client service channels, and implements both legacy queued synchronous transactions and newer asynchronous SDM mailbox transactions.

## Important APIs and Data Structures
`struct stratix10_svc_controller` owns channels, the gen_pool-backed shared memory, invoke function, SDM serialization mutex, and async controller. `struct stratix10_svc_chan` represents a named client channel with a FIFO, service thread, current client, and optional async channel. `struct stratix10_svc_data` is queued work for the secure-call thread. `struct stratix10_async_ctrl`, `struct stratix10_async_chan`, and `struct stratix10_svc_async_handler` manage async client IDs, job IDs, transaction hash table entries, callbacks, and SMCCC 1.2 responses.

Exported APIs include `stratix10_svc_request_channel_byname()`, `stratix10_svc_free_channel()`, `stratix10_svc_send()`, `stratix10_svc_done()`, `stratix10_svc_allocate_memory()`, `stratix10_svc_free_memory()`, `stratix10_svc_add_async_client()`, `stratix10_svc_remove_async_client()`, `stratix10_svc_async_send()`, `stratix10_svc_async_poll()`, and `stratix10_svc_async_done()`.

## Control Flow
Subsys init finds a firmware node compatible with `intel,stratix10-svc` or `intel,agilex-svc`, populates it, and registers the platform driver. Probe selects SMC or HVC from the DT `method` property, asks secure firmware for shared memory, remaps it into a gen_pool, initializes async support if firmware version is new enough, allocates four named channels, registers the RSU platform child, and populates child firmware devices.

Legacy clients call `stratix10_svc_send()`, which creates a per-channel CPU-bound kthread on first use and queues `stratix10_svc_data` into the channel FIFO. `svc_normal_to_secure_thread()` drains the FIFO, serializes access to SDM with `sdm_lock`, translates service commands into SIP SMC IDs, invokes firmware, and converts firmware statuses into `stratix10_svc_cb_data` callbacks. Async clients allocate a client/job transaction ID, insert a handler in a hash table before issuing the async SMC, poll by transaction ID, and call `done` to remove/free the handler.

## Dependencies
The driver depends on ARM SMCCC, Intel SIP SMC command definitions, the service-client ABI header, kthreads, kfifo, IDA, genalloc, hashtable, device tree platform population, and reserved secure-world shared memory. It also creates the RSU client device used by `stratix10-rsu.c`.

## Integration Points
Client drivers consume the exported service-layer symbols and named channels (`fpga`, `rsu`, `fcs`, `hwmon`). The FPGA manager path uses shared-memory buffers and data-claim/config-status commands. RSU uses both sync and async APIs. FCS/HWMON/mailbox commands are routed through the same command switch and callback translation.

## Risks
The service thread uses stack/local SMCCC result fields as callback data during callback execution, so callbacks must consume them synchronously. The global `svc_data_mem` list is shared across clients and needs the existing mutex discipline. SDM only accepts one command at a time, so missing unlocks or long polling can stall all clients. Async transaction IDs depend on correct IDA cleanup in every failure path. Shared-memory sizing/alignment errors cause probe failure and prevent all clients from binding.

## Test and Build Signals
Build signals are successful compilation with `CONFIG_OF`, ARM SMCCC, genalloc, kfifo, and Intel firmware headers. Runtime signals include probe log "Intel Service Layer Driver Initialized", successful child RSU device creation, service channel request/free cycles, shared-memory allocation/free for payload users, synchronous callback delivery for each command class, and async send/poll/done cleanup. Negative tests should cover invalid `method`, missing shared memory, firmware version too old for async, FIFO full, SDM busy, and timeout/error status mapping.
