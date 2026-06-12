# Research: sources/linux/drivers/mfd/ssbi.c

## Purpose

This file implements the Qualcomm Single-wire Serial Bus Interface parent driver. It provides exported byte read/write APIs for SSBI, SSBI2, and PMIC arbiter controller types and populates child devices from Device Tree.

## Important APIs/Data Structures

- `enum ssbi_controller_type` distinguishes basic SSBI, SSBI2, and PMIC arbiter controllers.
- `struct ssbi` stores MMIO base, spinlock, controller type, and selected read/write callbacks.
- `ssbi_read()` and `ssbi_write()` are exported child-driver APIs.
- `ssbi_read_bytes()` and `ssbi_write_bytes()` implement SSBI/SSBI2 command/status transactions.
- `ssbi_pa_read_bytes()` and `ssbi_pa_write_bytes()` implement PMIC arbiter transfers.
- `ssbi_wait_mask()` and `ssbi_pa_transfer()` provide busy-wait completion polling.

## Control Flow

Probe allocates state, maps the MMIO resource, reads `qcom,controller-type`, selects the controller enum and callback pair, initializes the spinlock, stores driver data, and calls `devm_of_platform_populate()`. Exported reads and writes take the spinlock with IRQ save, call the selected backend, and release the lock.

## Dependencies

The file depends on platform devices, OF properties, MMIO accessors, spinlocks, udelay polling, and `<linux/ssbi.h>` for the exported API declaration.

## Integration Points

PMIC child devices under the SSBI DT node use `ssbi_read()` and `ssbi_write()` against their parent device. The driver binds to `"qcom,ssbi"` and uses the `qcom,controller-type` property to select low-level behavior.

## Risks

All transfers busy-wait with a 100 microsecond timeout while holding a spinlock, so long hardware stalls become hard failures. SSBI byte loops do not increment the address inside the loop, which matches FIFO-style use only if callers and hardware expect repeated access to the same command address. Unsupported or missing controller-type properties fail probe. PMIC arbiter transfer denial returns `-EPERM`.

## Test/Build Signals

Build signals include exported `ssbi_read` and `ssbi_write` symbols. Runtime tests should cover each controller type, timeout and denial paths, concurrent child access serialization, and DT child population after successful MMIO mapping.
