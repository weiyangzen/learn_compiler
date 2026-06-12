# Research: sources/linux/drivers/staging/vme_user/vme_fake.c

## Purpose
`vme_fake.c` provides a software-only VME bridge for testing the VME framework without hardware. It emulates master/slave windows, interrupt generation, location monitors, CR/CSR allocation, and coherent allocation using ordinary kernel memory and a root device.

## Important APIs/data structures
The fake bridge exposes callbacks matching `struct vme_bridge`: `fake_slave_set/get`, `fake_master_set/get/read/write/rmw`, `fake_irq_set/generate`, LM set/get/attach/detach, slot lookup, and coherent allocation/free. `struct fake_driver` stores arrays of emulated `fake_slave_window` and `fake_master_window`, LM state and callbacks, tasklet-based interrupt state, CR/CSR backing memory, and a `vme_int` mutex. The module parameter `geoid` supplies the emulated VME geographical address.

## Control flow
`fake_init()` registers a root `vme` device, allocates bridge/private state, initializes a tasklet and resource lists, creates eight master resources, eight slave resources, one LM resource with four monitors, assigns callbacks, initializes CR/CSR memory, and registers the bridge. Master reads/writes translate the configured master base plus offset into matching enabled slave buffers and perform width-aware byte/word/dword accesses while checking location monitors. `fake_irq_generate()` records level/vector and schedules a tasklet that calls `vme_irq_handler()`. `fake_exit()` disables windows, unregisters the bridge, frees resources, and unregisters the root device.

## Dependencies
This file depends on kernel module, device, tasklet, mutex, spinlock, and allocation APIs, plus the VME framework headers. It does not depend on PCI or real VME hardware.

## Integration points
The fake bridge registers through `vme_register_bridge()` and can be consumed by clients such as `vme_user.c`. It is also useful for exercising `vme.c` resource allocation, IRQ dispatch, and LM dispatch behavior.

## Risks
The emulation is intentionally approximate: fake DMA is absent, IRQ acknowledgement is simulated by tasklet dispatch, and PCI addresses are pointer casts. The RMW comparison uses logical `&&` instead of bitwise `&`, which may not match intended mask semantics. Master/slave enabled flags are not consistently checked during read/write matching. Pointer arithmetic on `void *` depends on kernel compiler behavior.

## Test/build signals
Useful signals are module load with a valid `geoid`, successful `vme_register_bridge()`, `pr_info()` CR/CSR and system-controller messages, successful resource requests from a VME client, data round trips through configured fake master/slave windows, and tasklet-delivered generated interrupts.
