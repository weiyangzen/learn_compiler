# Research: sources/linux/arch/x86/kernel/callthunks.c

## Purpose
This file implements x86 call-thunk patching used for call-depth tracking and related return-stack/speculation hardening. It rewrites direct call sites to jump through synthetic thunk code placed in nop padding before target functions, and it also supports module and BPF JIT integration plus optional debugfs counters.

## Important APIs/Data Structures
- `skl_call_thunk_template` / `skl_call_thunk_tail`: assembler-defined thunk template copied into function padding.
- `struct core_text`: describes a core text range for builtin or module patching.
- Core patch helpers: `call_get_dest()`, `skip_addr()`, `patch_dest()`, `patch_call()`, `patch_call_sites()`, `callthunks_setup()`.
- Public entry points: `callthunks_patch_builtin_calls()`, `callthunks_translate_call_dest()`, `callthunks_patch_module_calls()`, and `x86_call_depth_emit_accounting()` under BPF JIT.
- Debug support: per-CPU counters under `CONFIG_CALL_THUNKS_DEBUG` and debugfs exposure through `callthunks_debugfs_init()`.

## Control Flow
At boot, `callthunks_patch_builtin_calls()` checks `X86_FEATURE_CALL_DEPTH`, locks `text_mutex`, walks the linker-provided `__call_sites` section, and patches each eligible call. For every call site, `call_get_dest()` decodes the instruction, `skip_addr()` filters destinations that must remain unpatched, `patch_dest()` verifies nop padding before the callee and copies in the thunk template, then `patch_call()` rewrites the original call to the thunk entry with `text_poke_early()`.

After builtin initialization, module code can invoke `callthunks_patch_module_calls()` to perform the same scan/patch process over a module’s text section. JITed BPF code can ask `x86_call_depth_emit_accounting()` to materialize the thunk template inline when needed. `callthunks_translate_call_dest()` is a lower-level helper that converts a raw destination to its thunked equivalent while holding `text_mutex`.

If debug options are enabled, an initcall creates `debugfs/callthunks/cpuN` files reporting per-CPU call/return/stuff/context-switch counters.

## Dependencies
- x86 instruction decoder and text patching infrastructure: `insn_decode_kernel()`, `text_poke_apply_relocation()`, `text_poke_early()`, `text_poke_copy_locked()`, `__text_gen_insn()`.
- Module loader and core-text helpers, kallsyms, debugfs, static call/BPF JIT, Xen and kexec entry symbols for skip logic.
- Linker-generated `__call_sites` metadata.

## Integration Points
- Part of x86 speculative hardening / call-depth tracking when `X86_FEATURE_CALL_DEPTH` is enabled.
- Supports module loading by patching per-module call sites.
- Supports BPF JIT code generation via `x86_call_depth_emit_accounting()`.
- Optional debugfs interface exposes live instrumentation counters.

## Risks
- The implementation relies on exact text layout and nop padding before callees. Unexpected compiler/linker layout changes can make a site unpatchable or unsafe.
- Bad instruction decode or incorrect relocation would patch executable text incorrectly, which is high-risk in early boot and module-load contexts.
- Skip logic is whitelist/blacklist driven; missing a sensitive target could break entry, kexec, tracing, or restart paths.

## Test/Build Signals
- Build-time signals include presence of `__call_sites` metadata and successful compilation of text-patching paths.
- Boot/runtime signals are the “Setting up call depth tracking” log, successful module patching, and absence of `Invalid padding area` warnings.
- Debugfs counters under `CONFIG_CALL_THUNKS_DEBUG && CONFIG_DEBUG_FS` provide an additional runtime verification path.
