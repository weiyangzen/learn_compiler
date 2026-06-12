# Research: sources/linux/arch/arm64/kernel/patching.c

## Purpose
Provides the low-level safe text and RX-memory patching primitives used across arm64 for alternatives, ftrace, static keys, kprobes, and JIT-like code installation.

## Important APIs/Data Structures
Key APIs are `aarch64_insn_read()`, `aarch64_insn_write()`, `aarch64_insn_write_literal_u64()`, `aarch64_insn_copy()`, `aarch64_insn_set()`, `aarch64_insn_patch_text_nosync()`, and `aarch64_insn_patch_text()`. Internally it uses `patch_map()/patch_unmap()` and the raw spinlock `patch_lock`.

## Control Flow
The file maps target text through fixmaps, serializes all writes with `patch_lock`, and uses nofault copies to read or modify instructions. Single-instruction patching writes the new little-endian encoding and then cleans/invalidate caches to PoU. Multi-instruction patching uses `stop_machine_cpuslocked()` so one CPU becomes the patching master while others spin until the update is complete and then execute an ISB.

## Dependencies
Depends on fixmap infrastructure, cache maintenance helpers, vmalloc-to-page translation for module/vmalloc text, stop_machine, and arm64 instruction format constants.

## Integration Points
This is foundational infrastructure used by ftrace, jump labels, module loader code, alternatives, kprobes, and any subsystem that needs to mutate executable kernel text safely.

## Risks
Text patching is architecture-critical. Address-class detection between core image text and vmalloc/module text must be right, and all writes need matching cache maintenance. Multi-CPU synchronization errors would leave a split instruction stream across cores.

## Test/Build Signals
The file has little logging, so invariants are enforced mostly by alignment checks and `BUG_ON` for impossible vmalloc mappings. The presence of `noinstr` and `__kprobes` annotations signals that recursion and instrumentation hazards were considered explicitly.
