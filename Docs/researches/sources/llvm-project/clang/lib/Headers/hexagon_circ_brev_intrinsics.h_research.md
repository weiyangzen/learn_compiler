# Research: sources/llvm-project/clang/lib/Headers/hexagon_circ_brev_intrinsics.h

Source group: `group-004934-06ed5d22c644`
Grouped report: `Docs/researches/groups/group-004934-06ed5d22c644_research.md`

## `sources/llvm-project/clang/lib/Headers/hexagon_circ_brev_intrinsics.h`
- **Purpose:** Hexagon-specific intrinsic wrapper header for circular-buffer and bit-reversed memory accesses, with an additional HVX-only masked store block. The comments map each macro to assembly syntax, prototype, instruction type, and execution slots.
- **Important symbols/configuration:** the public surface is mostly `Q6_*` macros such as `Q6_circ_load_update_D`, `Q6_circ_store_update_W`, `Q6_bitrev_load_update_H`, and `Q6_bitrev_store_update_B`. Lower down, `HEXAGON_circ_*` and `HEXAGON_brev_*` names are simple aliases to compiler builtins like `__builtin_circ_ldd` and `__builtin_brev_stw`. The HVX section is gated by `__HVX__`.
- **Dependencies:** includes `<hexagon_protos.h>` and `<stdint.h>`. All functionality depends on Hexagon builtins for circular and bit-reversed loads/stores; HVX masked stores additionally depend on `__BUILTIN_VECTOR_WRAP(__builtin_HEXAGON_V6_...)`.
- **Integration role:** this is a very thin ABI-adjacent frontend layer over Hexagon instructions. The macros preserve instruction-shaped calling patterns and encode buffer parameters into the immediates expected by the backend builtins.
- **Visible implementation details:** circular access macros scale `incr` by element width and pack `K` plus `bufsize` into a control word via shifts. Bit-reverse access macros derive the builtin argument from `1 << (16 - (log2bufsize + element_shift))`. Most load macros both write a destination object and update the pointer variable.
- **Risks:** these are macros, not inline functions, so they require lvalue-style arguments and mutate `ptr` directly. That makes expressions with side effects unsafe. Several encodings have no local validation: `(K-1)` / `(K-2)` can underflow, and the bit-reverse shift expression can go negative if `log2bufsize` is too large, which would be undefined in C. The documented “prototype” comments also look function-like, but the actual API semantics are macro-by-reference for `dest` and `ptr`.
- **Study notes:** the file is useful as an instruction map: the comment blocks tell you exactly which assembly form each macro is meant to represent. The HVX-only tail is separate from the circular/bit-reverse logic and only exposes masked vector stores, not loads.
