# Research: sources/libbpf/src/bpf_helpers.h

Source group: `group-004754-a728809ef301`
Grouped report: `Docs/researches/groups/group-004754-a728809ef301_research.md`

## `sources/libbpf/src/bpf_helpers.h`
Purpose: high-level authoring header for libbpf-style BPF programs. It layers C macros, attributes, and small inline utilities on top of `bpf_helper_defs.h` to make maps, programs, sections, logging, and iterators ergonomic and verifier-friendly.

Important symbols/configuration:
- Map/BTF declaration DSL:
  - `__uint`, `__type`, `__array`, `__ulong` are the standard libbpf map-definition field macros.
- ELF placement:
  - `SEC(name)` places programs/maps/licenses/externs into libbpf-interpreted ELF sections, with GCC-vs-Clang handling to suppress ignored-attribute noise.
- Inlining/visibility:
  - `__always_inline`, `__noinline`, `__weak`, `__hidden`.
  - `__hidden` is specifically documented as improving verifier treatment of non-static subprograms.
- CO-RE-safe utilities:
  - custom `offsetof` and `container_of` avoid patterns that can break field-offset relocation.
- Optimization control:
  - `barrier()` and `barrier_var()` prevent compiler transformations that can confuse the verifier.
  - `__bpf_unreachable()` intentionally traps if a supposedly-dead path survives compilation.
- Tail-call helper:
  - `bpf_tail_call_static()` uses inline BPF asm to force constant slot usage and preserve verifier/JIT assumptions for prog-array patching.
- Metadata/BTF annotations:
  - `__kconfig`, `__ksym`, `__kptr`, `__percpu_kptr`, `__uptr`, plus argument tags like `__arg_ctx`, `__arg_nonnull`, `__arg_trusted`.
- Variadic formatting helpers:
  - `BPF_SEQ_PRINTF`, `BPF_SNPRINTF`, `bpf_printk`, `bpf_stream_printk`, backed by the `___bpf_fill*` argument-packing macros.
- Iterator helpers:
  - weak `__ksym` declarations for `bpf_iter_num_*`.
  - `bpf_for_each`, `bpf_for`, and `bpf_repeat` wrap open-coded iterators into C `for` loops using cleanup attributes.

Dependencies:
- Directly includes `bpf_helper_defs.h`.
- Relies heavily on Clang/GCC builtins, statement expressions, cleanup attributes, `_Pragma`, `typeof`, and BPF backend behavior.
- Some pieces are conditional on compiler and target:
  - `bpf_tail_call_static()` is only emitted for supported compiler versions and `__bpf__`.
  - `bpf_ksym_exists()` differs for Clang vs GCC.

Integration role:
- This is the normal include users reach for when writing libbpf-based BPF code.
- It standardizes how BPF objects are declared in ELF/BTF so libbpf can discover maps, programs, externs, pinned objects, and kconfig/ksym references.
- It also encodes common verifier workarounds and compiler-shaping tricks in one place, reducing per-program boilerplate.

Risks:
- Macro-heavy API means error messages can be opaque, especially around variadic wrappers and iterator expansions.
- `SEC()` behavior intentionally differs between GCC and Clang because of compiler bugs/warnings; portability depends on those conditionals staying correct.
- `bpf_tail_call_static()` relies on exact inline-asm register setup and clobbers; changes here are JIT/verifier sensitive.
- `BPF_NO_GLOBAL_DATA` changes printk format storage semantics, which affects compatibility with environments that disallow global data sections.
- Iterator helpers depend on weak ksym support and cleanup-attribute codegen; toolchain regressions can break them.

Study notes:
- This file is best understood as three layers: declaration macros, compiler/verifier control macros, and convenience wrappers for logging/iteration.
- The `___bpf_fill*` and `___bpf_narg` machinery is reused across multiple formatting helpers; once understood, the rest of the macro stack is easier to read.
- `__hidden`, custom `offsetof`, and `barrier_var()` are small but important verifier-oriented details.
