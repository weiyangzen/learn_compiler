# Research: sources/linux/drivers/infiniband/ulp/srp/ib_srp.c

## Purpose
This file implements the Linux InfiniBand SCSI RDMA Protocol initiator driver. It registers an RDMA client named `srp`, exposes one `infiniband_srp` class device per RDMA port, accepts userspace target creation through the `add_target` sysfs attribute, logs into SRP targets over either IB/CM or RDMA/CM, and binds each live target to the SCSI midlayer through a `scsi_host_template`.

## Important APIs/Data Structures
Key module parameters tune scatter-gather sizing, memory registration behavior, reconnect timing, immediate data, and channel count: `cmd_sg_entries`, `indirect_sg_entries`, `allow_ext_sg`, `register_always`, `never_register`, `reconnect_delay`, `fast_io_fail_tmo`, `dev_loss_tmo`, `use_imm_data`, `max_imm_data`, and `ch_count`.

Core entry points include `srp_init_module()`, `srp_cleanup_module()`, `srp_add_one()`, `srp_remove_one()`, `add_target_store()`, `srp_queuecommand()`, `srp_recv_done()`, `srp_send_done()`, `srp_rport_reconnect()`, `srp_abort()`, `srp_reset_device()`, and `srp_reset_host()`. The driver registers `srp_client` with the InfiniBand core and `ib_srp_transport_functions` with the SRP transport.

The implementation is centered on `struct srp_device`, `struct srp_host`, `struct srp_target_port`, `struct srp_rdma_ch`, `struct srp_request`, `struct srp_iu`, and the fast-registration pool types. `srp_template` defines SCSI callbacks and host attributes such as `id_ext`, `ioc_guid`, `req_lim`, `ch_count`, and `allow_ext_sg`.

## Control Flow
Module initialization validates SRP wire-structure sizes with `BUILD_BUG_ON()`, normalizes module parameters, creates `srp_remove_wq`, attaches SRP transport operations, registers the `infiniband_srp` class, registers the SA client, and finally registers the IB client. Device discovery calls `srp_add_one()`, which allocates a protection domain, determines fast-registration capability and page sizing, and creates one class device per RDMA port.

Userspace writes a comma-separated target description to `add_target`. `add_target_store()` allocates a SCSI host, parses IB or IP/RDMA-CM options through `srp_parse_options()`, rejects duplicate target identities, computes memory registration pool sizing, allocates channel objects, creates CM IDs and QPs, logs in with `srp_send_req()`, and then calls `srp_add_target()` to add the rport and scan LUNs.

I/O enters through `srp_queuecommand()`. The driver chooses an RDMA channel from the block multiqueue tag, obtains an SRP IU and target credit, builds `SRP_CMD`, maps SCSI data through immediate data, direct descriptors, indirect descriptors, or fast-registration MRs, posts the send, and later completes commands from `SRP_RSP` handling in `srp_recv_done()`. Error paths queue transport-layer failure work, start SRP rport timers, and reconnect through `srp_rport_reconnect()`.

Removal marks targets as `SRP_TARGET_REMOVED`, schedules `srp_remove_work()`, removes SCSI hosts and rports, disconnects CM channels, frees QPs/CQs/IU rings/MR pools, then drops host and device references.

## Dependencies
This file depends on RDMA verbs, IB SA, IB CM, RDMA CM, the SCSI midlayer, and SRP transport helpers. It includes `ib_srp.h` for local structures and uses SRP protocol definitions from `<scsi/srp.h>`. It also relies on networking namespace helpers for RDMA/CM target addresses.

## Integration Points
The public integration surface is `/sys/class/infiniband_srp/srp-<ibdev>-<port>/add_target` plus read-only class and SCSI host attributes. The SCSI midlayer sees an initiator host through `srp_template`. The SRP transport sees reconnect, rport deletion, timeout, and terminate-I/O hooks through `ib_srp_transport_functions`. The InfiniBand core invokes `srp_add_one()`, `srp_remove_one()`, and `srp_rename_dev()` as RDMA devices appear, disappear, or change names.

## Risks
The most sensitive areas are lifetime and concurrency around CM callbacks, QP teardown, SCSI error handling, and asynchronous removal work. Request ownership is guarded by `srp_claim_req()`, but stale completions and error-handler races remain a primary risk. Memory registration settings affect both correctness and performance; unsafe global rkeys are used when fast registration is unavailable or disabled. The option parser accepts many target-creation knobs, so validation errors can produce failed logins or constrained queue depth. Multi-channel setup can partially succeed, which makes channel-count and queue mapping behavior important.

## Test/Build Signals
Build coverage requires `ib_srp.o` through the SRP ULP build configuration and the headers used here. Compile-time signals include the SRP structure `BUILD_BUG_ON()` checks in `srp_init_module()`. Runtime signals include module parameter validation, sysfs `add_target` return codes, login success or rejection logs, SCSI scan results, `req_lim`/`zero_req_lim` attributes, and reconnect or transport-failure messages.
