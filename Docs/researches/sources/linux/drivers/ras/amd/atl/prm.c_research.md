# Research: sources/linux/drivers/ras/amd/atl/prm.c

## Purpose
`prm.c` is the ATL bridge to ACPI Platform Runtime Mechanism address translation. It packages a normalized UMC address, socket ID, and bank/IPID into the AMD PRM parameter buffer and invokes the firmware PRM handler identified by `norm_to_sys_guid`.

## Important APIs/Data Structures
- Public entry point: `unsigned long prm_umc_norm_to_sys_addr(u8 socket_id, u64 bank_id, unsigned long addr)`.
- `struct norm_to_sys_param_buf` is the packed ABI buffer passed to ACPI PRM. It contains `norm_addr`, `socket`, `bank_id`, and an output pointer.
- External GUID: `norm_to_sys_guid` is defined in `system.c`.
- Firmware API: `acpi_call_prm_handler()` from `<linux/prmt.h>`.

## Control Flow
The function initializes a stack parameter buffer, points `out_buf` at local `ret_addr`, and calls the PRM handler. A zero return from ACPI PRM means `ret_addr` is valid and is returned. `-ENODEV` produces a debug-only message because PRM may not be present; other failures emit a once-only notice. On failure the negative error code is returned in the unsigned-long error-pointer style expected by the ATL caller.

## Dependencies
This file depends on ACPI PRMT support, the AMD-specific PRM GUID exported by `system.c`, and the ATL caller contract that treats `IS_ERR_VALUE()` returns as translation failures.

## Integration Points
`umc.c` calls `prm_umc_norm_to_sys_addr()` before falling back to ATL software translation. `system.c` can set `df_cfg.flags.prm_only` for future DF revisions where software decoding is unavailable, making this PRM path authoritative.

## Risks
The packed buffer layout is firmware ABI, so field order and sizes must match the AMD ACPI Porting Guide. The output pointer is passed to firmware, so incorrect handler behavior can leave `ret_addr` uninitialized, although the code trusts a zero return. Returning firmware errors as unsigned long values requires all callers to use `IS_ERR_VALUE()` semantics.

## Test/Build Signals
Build coverage requires ACPI PRMT declarations and ATL internal prototypes. Runtime signals are `PRM module/handler not available` debug messages for absent PRM, one-time notices for failed translations, and successful UMC MCA address conversion without invoking the software map/dehash path.
