# Research: sources/linux/drivers/hwtracing/stm/core.c

## Purpose
This file implements the STM class framework. It registers STM devices and STM source devices, manages master/channel allocation under policy nodes, dispatches protocol writes, exposes character device operations, handles STM source linking, and manages protocol driver registration.

## Important APIs/data structures
Important exported APIs are `stm_find_device()`, `stm_put_device()`, `stm_register_protocol()`, `stm_unregister_protocol()`, `stm_lookup_protocol()`, `stm_put_protocol()`, `stm_data_write()`, `stm_register_device()`, `stm_unregister_device()`, `stm_source_register_device()`, `stm_source_unregister_device()`, and `stm_source_write()`. Core structures from `stm.h` include `stm_device`, `stp_master`, `stm_output`, `stm_file`, `stm_source_device`, and `stm_protocol_driver`.

## Control flow
Module init registers `stm` and `stm_source` classes, initializes configfs policy support, initializes SRCU, and optionally requests the basic protocol. STM device registration creates a char device, class device, runtime-PM state, link lists, master allocation state, and policy mutexes. Character writes auto-assign a policy based on task name or `default` if no output exists, copy data from user space, and send it through the selected protocol. Ioctls set/get explicit policy IDs and options. mmap maps hardware channel MMIO when the STM driver provides an address callback. Source devices are linked through sysfs; linking finds an STM device, assigns channels through policy, calls STM/source link callbacks, and later `stm_source_write()` uses SRCU to write without the STM disappearing.

## Dependencies
The file depends on Linux class/device, char device, runtime PM, SRCU, uaccess, mmap prepare APIs, configfs policy functions from `policy.c`, and protocol/source definitions from `<linux/stm.h>` and `stm.h`.

## Integration points
Hardware STM drivers such as Intel STH call `stm_register_device()`. Protocol modules call `stm_register_protocol()`. Source modules call `stm_source_register_device()` and then write through `stm_source_write()`. Configfs policy nodes from `policy.c` define where channels can be allocated.

## Risks
Channel allocation combines spinlocks, policy references, and optional protocol `output_open()` callbacks; lock ordering must remain stable. `stm_lookup_protocol()` returns `0` when a protocol entry exists even if module reference acquisition failed, leaving output pointers dependent on the guarded assignment path. Source links use both mutex/spinlock and SRCU, so teardown ordering is subtle. Character writes are capped at one page.

## Test/build signals
Runtime signals include `/sys/class/stm`, `/sys/class/stm_source`, registered char devices, configfs policy assignment, successful `STP_POLICY_ID_SET/GET`, mmap of STH channels when supported, and clean unlink/unregister without SRCU use-after-free warnings.
