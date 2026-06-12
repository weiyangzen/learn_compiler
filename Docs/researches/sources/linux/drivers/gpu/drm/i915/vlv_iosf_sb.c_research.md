# Research: sources/linux/drivers/gpu/drm/i915/vlv_iosf_sb.c

## Purpose
This file implements Valleyview/Cherryview IOSF sideband access for i915. It serializes access to sideband units, handles the special P-unit acquisition workaround, and performs low-level sideband read/write transactions through uncore registers.

## Important APIs/data structures
Public APIs are `vlv_iosf_sb_get()`, `vlv_iosf_sb_put()`, `vlv_iosf_sb_read()`, `vlv_iosf_sb_write()`, `vlv_iosf_sb_init()`, and `vlv_iosf_sb_fini()`. Internal helpers map `enum vlv_iosf_sb_unit` to devfn, port, and opcode. `vlv_sideband_rw()` drives `VLV_IOSF_ADDR`, `VLV_IOSF_DATA`, and `VLV_IOSF_DOORBELL_REQ`.

## Control flow
Callers acquire one or more units with `vlv_iosf_sb_get()`, which may acquire the P-unit and then locks the IOSF mutex. Reads and writes verify the unit is locked, translate the unit to transaction fields, wait for the sideband doorbell to become idle, issue the transaction, and wait for completion. `vlv_iosf_sb_put()` clears the unit mask, unlocks, and releases P-unit state if needed.

## Dependencies
The file depends on DRM logging, i915 device/platform helpers, IOSF MBI P-unit helpers, i915 register definitions, uncore register accessors, mutexes, CPU latency QoS, and `on_each_cpu()`.

## Integration points
It is used by VLV/CHV display, power, clock, and suspend code that needs sideband register access outside the main MMIO register space.

## Risks
Missing get/put pairing or issuing reads without the lock can race sideband transactions. P-unit access is sensitive to CPU package sleep, hence the Valleyview latency workaround. Timeouts return errors for writes but reads collapse failures to zero after logging/warnings.

## Test/build signals
Build coverage comes from i915. Runtime signal includes absence of IOSF timeout debug logs, lockdep complaints, and WARNs about invalid or unlocked units.
