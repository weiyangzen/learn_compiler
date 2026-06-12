# Research: sources/linux/arch/x86/platform/intel/iosf_mbi.c

## Purpose
This file implements the Intel IOSF sideband mailbox interface driver, providing serialized mailbox read/write/modify primitives and a PMIC bus arbitration layer used on several Atom-family SoCs.

## Important APIs/Data Structures
- Exported mailbox primitives: `iosf_mbi_read()`, `iosf_mbi_write()`, and `iosf_mbi_modify()`.
- Availability and PMIC-arbitration APIs: `iosf_mbi_available()`, `iosf_mbi_punit_acquire()`, `iosf_mbi_punit_release()`, `iosf_mbi_block_punit_i2c_access()`, `iosf_mbi_unblock_punit_i2c_access()`, and notifier registration helpers.
- Global singleton state includes `mbi_pdev`, spinlock serialization, PMIC access counters, semaphore address, waitqueue, and PM QoS request.
- Optional debugfs support exposes `mdr`, `mcrx`, and `mcr` transactions when `CONFIG_IOSF_MBI_DEBUG` is enabled.

## Control Flow
- PCI probe enables the mailbox device, stores a reference in `mbi_pdev`, and records any platform-specific PMIC semaphore address.
- Mailbox accessors construct MCR/MCRX values and perform serialized PCI config-space transactions under `iosf_mbi_lock`.
- PMIC bus blocking first waits for in-flight P-Unit accesses, then broadcasts notifiers, raises CPU latency QoS to avoid deep idle states, requests the P-Unit semaphore, and polls for acquisition.
- Unblocking decrements nesting, resets the semaphore and QoS state when the nesting count reaches zero, and wakes waiters.

## Dependencies
- Uses PCI config-space access to the mailbox device rather than MMIO.
- Depends on PM QoS, notifier chains, waitqueues, and capability checks for debugfs raw access.
- SoC-specific device IDs decide whether PMIC semaphore support exists.

## Integration Points
- Exported mailbox routines are the sideband transport used by Quark IMR and other platform code.
- PMIC arbitration APIs are intended for I2C controller and PMIC-related drivers that share the bus with the P-Unit.
- Optional debugfs gives privileged developers direct hardware inspection and command injection.

## Risks
- Raw sideband access is extremely low level; programming the wrong port/opcode can destabilize hardware.
- PMIC semaphore handling depends on precise ordering with CPU idle constraints; mistakes can hang the SoC.
- The driver is singleton-style and intentionally lacks hot-unplug semantics.

## Test/Build Signals
- Built as a module-style driver when `CONFIG_IOSF_MBI` is enabled.
- Probe success, timeout/reset logs around P-Unit semaphore handling, and optional `iosf_sb` debugfs nodes are key runtime signals.
