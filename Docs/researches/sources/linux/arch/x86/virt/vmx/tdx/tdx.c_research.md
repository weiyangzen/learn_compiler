# Research: sources/linux/arch/x86/virt/vmx/tdx/tdx.c

## Purpose
Implements the x86 host-side TDX enablement path and the runtime host/KVM-facing TDX module wrappers. The file initializes the TDX module, builds TDMR/PAMT metadata from usable system memory, manages host KeyIDs, blocks incompatible memory hotplug, and exports most TDH.* helpers that KVM uses to create and manage TDs and VPs.

## Important APIs/Data Structures
- `struct tdx_sys_info tdx_sysinfo`: cached module metadata populated through `TDH_SYS_RD`.
- `struct tdmr_info_list tdx_tdmr_list` and `struct tdx_memblock`: in-kernel representation of TDMRs and the fixed set of TDX-usable memory ranges.
- `tdx_init()`: records KeyID partitioning, disables incompatible suspend paths, registers the memory notifier, and marks the platform TDX-capable.
- `tdx_enable()`: `subsys_initcall` that validates CPU features, wires CPU hotplug/syscore hooks, and performs module initialization.
- Exported KVM helpers such as `tdh_mng_create()`, `tdh_vp_enter()`, `tdh_mem_page_add()`, `tdh_vp_init()`, and KeyID alloc/free helpers.

## Control Flow
Boot starts in `tdx_init()`, which reads `MSR_IA32_MKTME_KEYID_PARTITIONING`, rejects unsupported hibernation/S3 combinations, and registers `tdx_memory_notifier()` so later onlining outside the boot-time TDX memory set is rejected. The actual module bring-up happens in `tdx_enable()`: it installs CPU hotplug callbacks, then `init_tdx_module()` reads module metadata, constructs a stable `tdx_memlist`, allocates and populates TDMRs, allocates PAMTs, submits `TDH_SYS_CONFIG`, runs `TDH_SYS_KEY_CONFIG` once per package, and loops `TDH_SYS_TDMR_INIT` until every TDMR is fully initialized. After that, syscore suspend/resume/shutdown hooks keep VMX references balanced and runtime helpers expose individual TDH operations to KVM.

## Dependencies
- TDX SEAMCALL wrappers from `tdxcall.S` and helper macros/types from `asm/tdx.h` and local `tdx.h`.
- x86 virtualization/feature infrastructure such as `x86_virt_get_ref()`, CPU hotplug, syscore ops, and MCE reporting.
- Linux memory topology and allocator paths: memblock iteration, NUMA node lookup, hotplug notifier registration, and cache flushing helpers.

## Integration Points
- KVM consumes the exported `EXPORT_SYMBOL_FOR_KVM` TDH helper surface and `tdx_get_sysinfo()`.
- CPU hotplug uses `tdx_online_cpu()`/`tdx_offline_cpu()` to keep SEAMCALL-capable CPUs available on all packages when active HKIDs exist.
- Memory hotplug is constrained by `tdx_memory_notifier()` to preserve the static TDX memory layout established at boot.
- MCE reporting calls `tdx_dump_mce_info()` to classify machine checks hitting TDX-private memory.

## Risks
- Initialization depends on strict CPU feature, KeyID, and firmware/module availability; failures abort the whole subsystem early.
- `tdx_offline_cpu()` intentionally blocks offlining the last CPU in a package while guest HKIDs exist, which can surprise operators.
- PAMT/TDMR setup and rollback are sensitive to cache coherency and partial initialization; the erratum/reset paths show this is hardware-fragile code.
- `paddr_is_tdx_private()` is documented as imprecise in narrow windows, especially around PAMTs and shared/private conversion edges.

## Test/Build Signals
- Built as part of x86 TDX host support and entered through `subsys_initcall(tdx_enable)`.
- Emits explicit `pr_err()/pr_info()` status for module load, KeyID layout, PAMT sizing, and failure causes.
- Heavy use of `WARN_ON`, `BUG`-style assumptions, and negative errno conversion around SEAMCALLs indicates this code is validated mostly through boot-time integration and KVM/host exercise rather than standalone unit tests.
