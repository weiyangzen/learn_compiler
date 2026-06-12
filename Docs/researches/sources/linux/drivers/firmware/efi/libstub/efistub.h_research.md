# Research: sources/linux/drivers/firmware/efi/libstub/efistub.h

## Purpose

This header is the contract for the EFI stub mini-environment. It defines service-call wrappers, EFI constants missing from generic headers, protocol structs, device-path helpers, event structures, and prototypes shared by architecture stubs and common helper files.

## Important APIs/Data Structures

- Call macros `efi_bs_call`, `efi_rt_call`, `efi_dxe_call`, `efi_call_proto`, `efi_fn_call`, and `efi_table_attr` abstract native and mixed-mode EFI calls.
- Logging macros (`efi_info`, `efi_warn`, `efi_err`, `efi_debug`, and once variants) route through stub `efi_printk`.
- Memory, event, graphics, file, PCI, RNG, TPM/CC, RISC-V boot, SMBIOS, LoadOption, and unaccepted-memory structs/constants live here.
- Public prototypes include `efi_stub_common`, `efi_boot_kernel`, `efi_exit_boot_services`, `efi_get_memory_map`, `efi_random_alloc`, `efi_setup_graphics`, `efi_load_initrd`, `handle_kernel_image`, `efi_enter_kernel`, and zboot decompression hooks.
- Inline fallbacks cover absent features such as DTB loading, TPM mitigation, and x86 5-level paging.

## Control Flow

There is no single runtime flow; the header shapes all stub flows by normalizing firmware access. Source files include it to call EFI boot services, inspect protocol fields safely, publish configuration tables, and call architecture hooks. Compile-time `IS_ENABLED()` and `#ifdef` sections choose whether features become real declarations, weak hooks, or no-op inline fallbacks.

## Dependencies

It depends on `<linux/efi.h>`, kernel compiler/type helpers, architecture EFI definitions, and selected kernel structs that are forward-declared to avoid pulling in the full kernel environment. Many declarations intentionally mirror UEFI wire layouts and Linux boot ABI structs.

## Integration Points

Every listed libstub C file depends on this header. It is also the bridge to architecture code through hooks such as `efi_get_kimg_min_align()`, `efi_icache_sync()`, `arch_accept_memory()`, and `efi_enter_kernel()`. Any ABI mismatch here propagates to firmware calls, boot parameter construction, and kernel EFI initialization.

## Risks

Because this file encodes protocol layouts and calling conventions, small type or packing mistakes can become firmware crashes. Mixed-mode call handling is especially sensitive on x86. The header also centralizes feature fallbacks, so an incorrect inline no-op can silently remove security or handoff behavior when a config option is disabled.

## Test/Build Signals

The primary build signal is successful compilation of all EFI stub variants that include this header, including mixed-mode and zboot configurations. Runtime signals are indirect: working EFI service calls, valid graphics/initrd/random/TPM config tables, successful architecture handoff, and absence of early firmware-call faults.
