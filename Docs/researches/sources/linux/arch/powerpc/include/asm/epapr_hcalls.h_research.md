# Research: sources/linux/arch/powerpc/include/asm/epapr_hcalls.h

## Purpose
Implements inline C wrappers for the ePAPR hypervisor call interface on PowerPC.

## Important APIs/data structures
The file defines clobber-list macros `EV_HCALL_CLOBBERS*`, exports `epapr_paravirt_enabled` and `epapr_hypercall_start`, and provides many inline wrappers such as `ev_int_set_config()`, `ev_int_get_config()`, `ev_int_set_mask()`, `ev_int_eoi()`, byte-channel send/receive/poll helpers, `ev_doorbell_send()`, `ev_idle()`, and generic `epapr_hypercall*()` variants.

## Control flow
Each wrapper loads the hypercall token into `r11`, places arguments in the documented call registers, branches to `epapr_hypercall_start`, then interprets `r3` as the return status and extracts any returned register values into out parameters. When `CONFIG_EPAPR_PARAVIRT` is off, the early-init hook is stubbed and the generic hypercall helper path returns `-ENOSYS`.

## Dependencies
Depends on `uapi/asm/epapr_hcalls.h`, `linux/types.h`, `linux/errno.h`, and `asm/byteorder.h`, plus PowerPC inline assembly register constraints.

## Integration points
Used by paravirtualized drivers and platform code that talk to an ePAPR hypervisor for interrupts, byte channels, doorbells, idling, and generic hypercalls.

## Risks
The register ABI is explicit and unforgiving. Incorrect clobber selection or parameter register assignment can corrupt caller state. The wrappers also rely on a callable `epapr_hypercall_start` trampoline being present.

## Test/build signals
Build signals include successful compilation of inline assembly call sites. Runtime confidence comes from working hypervisor services and clean `-ENOSYS` fallback behavior when paravirt is absent.
