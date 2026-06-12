# Research: sources/linux/drivers/nvmem/meson-efuse.c

## Purpose
Implements an Amlogic Meson GX eFuse NVMEM provider using secure monitor firmware calls instead of direct MMIO.

## Important APIs/data structures
The read/write callbacks call `meson_sm_call_read()` and `meson_sm_call_write()` with `SM_EFUSE_READ` and `SM_EFUSE_WRITE`. Probe queries `SM_EFUSE_USER_MAX` to size the provider.

## Control flow
Probe resolves the `secure-monitor` phandle, obtains firmware, enables the gate clock, asks firmware for the maximum user size, fills byte-stride NVMEM config, and registers. Accesses are forwarded synchronously to the secure monitor.

## Dependencies
Depends on Meson secure monitor firmware APIs, clocks, OF phandles, platform driver registration, and NVMEM core.

## Integration points
Matches `amlogic,meson-gxbb-efuse`; NVMEM cells can use legacy fixed OF cells under the provider.

## Risks
No secure-monitor node or unavailable firmware defers/fails probe. Secure firmware controls actual access policy, so write behavior may vary independently of the kernel provider.

## Test/build signals
Probe errors include missing secure monitor, failed clock, and failed max-user query. Successful registration exposes an NVMEM size reported by firmware.
