# Research: sources/linux/drivers/firmware/efi/runtime-wrappers.c

## Purpose

This file implements generic serialized wrappers for EFI Runtime Services. It funnels runtime calls through a workqueue, switches into architecture EFI mappings, checks firmware-corrupted IRQ flags, and publishes the callable function table in `struct efi`.

## Important APIs/Data Structures

- `union efi_rts_args` stores argument packs for all supported runtime calls.
- Global `struct efi_runtime_work efi_rts_work` holds one queued call, completion, caller, ID, args, and status.
- `efi_runtime_lock` serializes firmware runtime access; `efi_runtime_lock_owner` supports assertions.
- `efi_call_rts()` is the workqueue dispatcher that calls the selected firmware function.
- `__efi_queue_work()` queues and waits for work.
- `virt_efi_*` wrappers implement get/set time, variables, monotonic count, reset, capsules, and optional ACPI PRM handler calls.
- `efi_native_runtime_setup()` installs these wrappers into global `efi` function pointers.

## Control Flow

A public wrapper takes `efi_runtime_lock`, packages arguments with `efi_queue_work()`, and waits for completion. The work item records the owner, calls `arch_efi_call_virt_setup()`, saves interrupt flags, dispatches by runtime-service ID, checks/restores corrupted flags, tears down the arch mapping, stores status, and completes the caller. Nonblocking variable calls use `down_trylock()` and call firmware directly through pointer wrappers. ResetSystem uses a trylock and direct call because it may not return.

## Dependencies

It depends on workqueues, completions, semaphores, IRQ flag helpers, global EFI runtime descriptors, architecture `arch_efi_call_virt_setup/teardown`, and optional ACPI PRMT support.

## Integration Points

Architecture runtime enablement calls `efi_native_runtime_setup()` after page tables are ready. Subsystems such as efivarfs, pstore, RTC/time, capsule updates, reboot, and ACPI PRM call through the global `efi.*` function pointers installed here.

## Risks

Only one runtime call can be in flight because `efi_rts_work` is global. Firmware may corrupt IRQ flags, requiring detection and tainting. Workqueue scheduling means wrappers cannot be used before `efi_rts_wq` is ready. Nonblocking paths bypass the workqueue and must still respect mapping/locking assumptions on architectures where direct calls are valid.

## Test/Build Signals

Build signals include EFI runtime support linking architecture hooks and optional PRMT paths. Runtime signals include working EFI variables/time/capsule/reboot, warnings when runtime services are disabled, firmware IRQ flag corruption warnings, and lock assertions catching direct firmware calls without serialization.
