# Research: sources/linux/arch/powerpc/include/asm/ultravisor.h

## Purpose
Inline helper layer for invoking ultravisor services and guarding PTCR writes on ultravisor-enabled systems. The header comment frames it as Ultravisor definitions In ultravisor enabled systems, PTCR becomes ultravisor privileged only for writing and an attempt to write to it will cause a Hypervisor Emulation.

## Important APIs/Data Structures
Key callable entry points include `early_init_dt_scan_ultravisor`, `set_ptcr_when_no_uv`, `uv_register_pate`, `ucall_norets`, `uv_share_page`, `uv_unshare_page`, `uv_unshare_all_pages`, `uv_page_in`. Important compile-time constants/macros include `_ASM_POWERPC_ULTRAVISOR_H`. Its direct include surface ties it to `asm/asm-prototypes.h`, `asm/ultravisor-api.h`, `asm/firmware.h`.

## Control Flow
This header is mostly declarative, so control flow lives in its consumers. They include the file, call helpers such as `early_init_dt_scan_ultravisor`, `set_ptcr_when_no_uv`, `uv_register_pate`, `ucall_norets`, `uv_share_page`, `uv_unshare_page`, and use the macros and layouts here to decide the next low-level architecture step.

## Dependencies
Direct include dependencies are `asm/asm-prototypes.h`, `asm/ultravisor-api.h`, `asm/firmware.h`.

## Integration Points
The visible integration points are the out-of-line helpers declared here, especially `early_init_dt_scan_ultravisor`, `set_ptcr_when_no_uv`, `uv_register_pate`, `ucall_norets`, `uv_share_page`, plus the subsystems that include this header for constants or layout definitions.

## Risks
Because this is a low-level architecture header, small declaration mistakes can miscompile distant consumers or break runtime behavior far from the edit site.

## Test/Build Signals
The first build signal is a clean compile of the architecture objects that include this header. The declared helpers most likely to show up in symbol maps, stack traces, or link failures are `early_init_dt_scan_ultravisor`, `set_ptcr_when_no_uv`, `uv_register_pate`, `ucall_norets`.
