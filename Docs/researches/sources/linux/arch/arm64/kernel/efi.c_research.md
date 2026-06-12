# Research: sources/linux/arch/arm64/kernel/efi.c

## Purpose
This file implements arm64-specific EFI runtime support: runtime memory mapping policy, permission tightening, runtime call context setup/teardown, exception recovery, and allocation of the dedicated EFI runtime stack.

## Important APIs and Data Structures
- `region_is_misaligned()`: classifies EFI memory descriptors that are not aligned to the kernel page size.
- `create_mapping_protection()`, `efi_create_mapping()`: derive page-table attributes from EFI memory descriptor type/attributes and install mappings into `efi_mm`.
- `efi_set_mapping_permissions()`: post-process page mappings to apply RO/XP/BTI bits once page-granular mappings exist.
- `arch_efi_call_virt_setup()` / `arch_efi_call_virt_teardown()`: enter and leave the runtime-service calling context.
- `efi_runtime_fixup_exception()`: converts synchronous exceptions in firmware into a controlled abort path that disables further runtime services.
- `efi_rt_stack_top`: top of the dedicated runtime stack consumed by `efi-rt-wrapper.S`.
- `arm64_efi_rt_init()`: allocates the runtime stack and disables runtime services if allocation fails.

## Control Flow
During EFI init, generic EFI code iterates memory descriptors and calls `efi_create_mapping()` here. The helper chooses device or normal memory attributes, uses RO/RWX hints from EFI attributes, and forces page mappings for misaligned regions or runtime code/data. After generic parsing confirms page-granular mappings, `efi_set_mapping_permissions()` walks the PTEs again to set read-only, execute-never, and BTI guard-page bits precisely.

Runtime invocation is bracketed by `arch_efi_call_virt_setup()` and `arch_efi_call_virt_teardown()`. Setup asserts the runtime lock, chooses either `kthread_use_mm(&efi_mm)` plus `migrate_disable()` for preemptible kernel threads or a lighter `efi_virtmap_load()` path otherwise, enables TTBR0 access, applies the post-TTBR workaround, and brackets floating-point state with `__efi_fpsimd_begin()`. Teardown reverses those changes, deferring TTBR0 restoration until after FPSIMD teardown and MM/virtmap cleanup.

If firmware faults synchronously while `current_in_efi()` and executing below `TASK_SIZE_64`, `efi_runtime_fixup_exception()` logs the failure, taints the kernel, clears `EFI_RUNTIME_SERVICES`, and rewrites the interrupted registers so return goes through `__efi_rt_asm_recover` with `EFI_ABORTED`.

`arm64_efi_rt_init()` runs as a core initcall, allocating a vmapped stack of at least 8 KiB and publishing `efi_rt_stack_top`. If allocation fails, the file proactively disables EFI runtime services rather than leaving a partially functional path.

## Dependencies
- Generic EFI core types and flags from `linux/efi.h`.
- Arm64 MM helpers such as `create_pgd_mapping()`, page-protection macros, BTI support, and `apply_to_page_range()`.
- Thread/MM helpers `kthread_use_mm()`, `kthread_unuse_mm()`, `migrate_disable()`, and TTBR0/uaccess helpers.
- FPSIMD bracketing via `__efi_fpsimd_begin()` / `__efi_fpsimd_end()`.
- Assembly wrapper and recovery symbols from `efi-rt-wrapper.S`.

## Integration Points
- Consumed by generic EFI runtime infrastructure to build `efi_mm` and perform runtime calls safely on arm64.
- Shares the runtime stack and exception-recovery protocol with `efi-rt-wrapper.S`.
- Touches global user-access and TTBR state, so it interacts with entry/exit assumptions from `entry.S`.
- Exposes `efi_poweroff_required()` for reset/poweroff policy.

## Risks
- Misaligned runtime regions are tricky: the code deliberately sacrifices strict permissions to avoid block-mapping alias problems across adjacent EFI regions.
- Runtime calls can execute in either kthread/MM-switched or ordinary task contexts; getting that split wrong could resume a preempted call on the wrong CPU or wrong page tables.
- A single firmware exception permanently disables runtime services for safety.
- Permission handling is two-phase; if the generic EFI memory-attribute code ever violated the page-mapping precondition, the `apply_to_page_range()` walk would be unsafe.

## Test/Build Signals
- `core_initcall(arm64_efi_rt_init)` is the key lifecycle marker.
- Behavior depends on `EFI_RUNTIME_SERVICES` availability and config features like BTI and shadow call stack.
- Runtime signals include `Failed to allocate EFI runtime stack`, `register x18 corrupted by EFI ...`, and `Unable to handle ... in EFI runtime service`.
- There are no selftests in this file; validation is primarily successful EFI boot/runtime services, safe shutdown paths, and graceful disabling after firmware faults.
