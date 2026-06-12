# Research: sources/linux/drivers/tee/optee/core.c

## Purpose
`core.c` is the common OP-TEE module core. It registers both SMC and FF-A ABI front ends, manages shared device attributes, supplicant/client context lifecycle, RPMB discovery notifications, OP-TEE bus scanning, revision reporting, and common teardown.

## Important APIs/Data Structures
Important exports are `optee_get_revision()`, `optee_open()`, `optee_release()`, `optee_release_supp()`, `optee_remove_common()`, `optee_set_dma_mask()`, `optee_set_dev_group()`, `optee_bus_scan_rpmb()`, and `optee_rpmb_intf_rdev()`. It defines the global notifier `optee_rpmb_intf_added`, the RPMB class interface, and sysfs attribute `rpmb_routing_model`.

## Control Flow
Module init skips kdump kernels, registers the RPMB interface if reachable, then attempts SMC and FF-A ABI registration; the module loads if at least one succeeds. Opening the supplicant device enforces a single supplicant context and schedules OP-TEE bus scanning once. Release closes all outstanding sessions and, for supplicant contexts, aborts queued supplicant requests. Common removal unregisters RPMB notifiers, cancels work, unregisters OP-TEE client devices, uninitializes notifications and argument caches, closes the internal context, unregisters TEE devices, frees the SHM pool, and tears down supplicant/RPMB/call-queue state.

## Dependencies
It depends on the TEE core, RPMB subsystem, Linux module init/exit, workqueues, notifier chains, DMA mask helpers, and ABI registration functions from `smc_abi.c` and `ffa_abi.c`.

## Integration Points
Both ABI probes allocate `struct optee` and then use these common helpers. `device.c` performs OP-TEE bus enumeration scheduled from this file. `rpc.c` uses the RPMB routing state exposed via sysfs.

## Risks
Module initialization must unwind RPMB registration if both ABIs fail. The supplicant device is single-open; incorrect `supp.ctx` handling can block tee-supplicant restart. Removal ordering is important because TEE devices must be unregistered before pools and caches are freed. RPMB scanning is asynchronous and must tolerate no device being available.

## Test/Build Signals
Signals include successful module load with either SMC or FF-A, absence of initialization in kdump kernels, correct `rpmb_routing_model` sysfs output, single-open enforcement for supplicant device, OP-TEE bus device enumeration after supplicant open, and clean ABI unregister on module exit.
