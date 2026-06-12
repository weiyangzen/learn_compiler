# Research: sources/linux/arch/sparc/net/bpf_jit_asm_32.S

## Purpose
Implements the SPARC32 out-of-line skb data access helpers used by the classic BPF JIT for absolute, indirect, aligned, unaligned, and negative packet offsets.

## Important APIs/Data Structures
- Exported helper labels include `bpf_jit_load_word*`, `bpf_jit_load_half*`, `bpf_jit_load_byte*`, and `bpf_jit_load_byte_msh*` variants.
- Shared slow paths use `skb_copy_bits()` and `bpf_internal_load_pointer_neg_helper()`, and `bpf_error` forces a zero return through the saved `%o7` path.

## Control Flow
- Fast paths handle in-head packet data directly, with separate unaligned-load assembly for word and halfword cases.
- Slow paths save a register window, call generic helpers, reload the copied bytes from stack scratch space, and branch to the error epilogue when the helper reports failure.
- Negative-offset paths first clamp against `SKF_MAX_NEG_OFF` and then use the dedicated negative helper.

## Dependencies
- Shares register conventions from `bpf_jit_32.h` and relies on generic networking helpers exported by the core BPF/skbuff stack.

## Integration Points
- Called by JIT-generated classic BPF code emitted from `bpf_jit_comp_32.c` whenever direct packet access is needed.

## Risks
- The file mixes helper-call ABI preservation, alignment handling, and direct packet loads; a bug can surface only for specific offset classes or packet layouts.
- `bpf_error` must stay aligned with the JIT epilogue convention that stores `%o7` in `r_saved_O7`.

## Test/Build Signals
- Build signal is successful assembly and symbol resolution against the networking helper APIs.
- Runtime signals include correct packet-filter results for aligned, unaligned, and negative-offset loads.
