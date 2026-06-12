# Research: sources/linux/samples/livepatch/livepatch-callbacks-demo.c

## Purpose

Livepatch sample demonstrating pre/post patch and unpatch callbacks for vmlinux and module objects.

## Important APIs and Data Structures

Uses `struct klp_patch`, `struct klp_object`, `struct klp_func`, object callback hooks, `klp_enable_patch()`, module parameter `pre_patch_ret`, and `MODULE_INFO(livepatch, "Y")`.

## Control Flow

Init enables a livepatch containing three objects: vmlinux with no functions, `livepatch_callbacks_mod` with callbacks only, and `livepatch_callbacks_busymod` with a replacement for `busymod_work_func`. Callback helpers log object/module state and pre-patch can fail with the configured return code.

## Dependencies

Depends on livepatch core, module state names, target support modules, and kernel workqueue type definitions for the replacement function signature.

## Integration Points

Built with livepatch samples and used with the callback support modules to observe callback ordering and module-load interactions.

## Risks

A nonzero `pre_patch_ret` intentionally blocks patching/loading of target modules; callbacks must not assume `obj->mod` is present for vmlinux; target function names must match exactly.

## Test and Build Signals

Build with livepatch. Runtime signals are livepatch sysfs `enabled`, callback logs for vmlinux/modules, patched busymod work output, and clean disable before removal.
