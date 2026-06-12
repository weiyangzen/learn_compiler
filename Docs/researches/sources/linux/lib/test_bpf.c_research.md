# Research: sources/linux/lib/test_bpf.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5ee5268ecea9_0001: lines 1-10903
- chunk_6689b413f3ce_0002: lines 10904-15771

## Synthesized Findings

### chunk_5ee5268ecea9_0001 lines 1-10903

# Chunk Research: chunk_5ee5268ecea9_0001

Source path: `sources/linux/lib/test_bpf.c`
Line range: 1-10903

## Scope and Purpose

This chunk is the opening and largest test-definition shard for the kernel module `lib/test_bpf.c`, a self-test suite for classic BPF socket filters and internal/eBPF interpreter/JIT behavior. It defines the common `struct bpf_test` descriptor, constants and flags used by the eventual runner, many dynamic program-generation helpers, and the first portion of the global `tests[]` table.

Visible tests cover classic BPF register transfer, ALU, packet load, ancillary skb metadata, verifier rejection cases, JIT stress cases, eBPF ALU/JMP/memory/atomic/endian semantics, large generated programs, and the beginning of fragmented skb `LD_IND`/`LD_ABS` cases. The chunk ends mid-table at the `LD_ABS word mixed head/frag` test that starts after line 10903.

## APIs and Data Structures

- `struct bpf_test` is the central test case contract. It stores `descr`, a union of inline classic `struct sock_filter insns[MAX_INSNS]`, inline internal `struct bpf_insn insns_int[MAX_INSNS]`, or dynamically allocated `ptr.insns/ptr.len`, an `aux` flag byte, inline packet `data`, up to `MAX_SUBTESTS` expected `{data_size, result}` pairs, optional `fill_helper`, `expected_errcode`, optional `frag_data`, explicit `stack_depth`, and custom `nr_testruns`.
- Type flags are `CLASSIC` and `INTERNAL`, masked by `TEST_TYPE_MASK`; visible auxiliary flags include `FLAG_NO_DATA`, `FLAG_EXPECTED_FAIL`, `FLAG_SKB_FRAG`, `FLAG_VERIFIER_ZEXT`, and `FLAG_LARGE_MEM`.
- Constants define harness sizing and synthetic skb metadata: `MAX_SUBTESTS`, `MAX_TESTRUNS`, `MAX_DATA`, `MAX_INSNS`, `MAX_K`, `SKB_TYPE`, `SKB_MARK`, `SKB_HASH`, `SKB_QUEUE_MAP`, VLAN constants, and device identity constants.
- Register aliases `R0` through `R10` map to `BPF_REG_*` for compact internal/eBPF instruction definitions.
- This chunk relies heavily on kernel BPF instruction-construction macros from included headers: `BPF_STMT`, `BPF_JUMP`, `__BPF_STMT`, `__BPF_JUMP`, `BPF_ALU*_IMM`, `BPF_ALU*_REG`, `BPF_JMP*_IMM`, `BPF_JMP*_REG`, `BPF_LD_IMM64`, `BPF_STX_MEM`, `BPF_ST_MEM`, `BPF_LDX_MEM`, `BPF_LDX_MEMSX`, `BPF_ATOMIC_OP`, `BPF_EXIT_INSN`, `BPF_ENDIAN`, `BPF_BSWAP`, and related helpers.
- Dynamic helpers use kernel allocation and utility APIs including `kmalloc_objs`, `kmalloc_array`, `prandom_seed_state`, `prandom_u32_state`, `memcpy`, `div64_u64`, `div64_u64_rem`, `BUG_ON`, `ARRAY_SIZE`, `BIT`, and byte-order macros such as `cpu_to_be16`, `cpu_to_le64`.

## Dynamic Fill Helpers

The fill helpers materialize large or generated BPF programs into `self->u.ptr` and return `0` or `-ENOMEM`.

- `bpf_fill_maxinsns1` through `bpf_fill_maxinsns13` generate classic or internal programs around `BPF_MAXINSNS`: maximum literal returns, repeated literals, deterministic random adds, one-too-many instruction rejection, long jumps, ancillary loads, CPU calls, jump-heavy layouts, backward jumps, edge-hopping patterns, MSH-heavy programs, and `ld_abs+get_processor_id`.
- `__bpf_fill_ja` and `bpf_fill_ja` create jump/gap patterns intended to stress classic JIT branch layout passes.
- `__bpf_fill_stxdw`, `bpf_fill_stxw`, and `bpf_fill_stxdw` allocate internal programs that repeatedly use atomic add (`BPF_STX_XADD`) against stack memory and set `stack_depth = 40`.
- `__bpf_ld_imm64` copies a two-instruction immediate load into a caller buffer and returns its instruction count. Most generated internal programs depend on this helper.
- `__bpf_fill_max_jmp` and its wrappers create very large internal programs with a branch offset around `S16_MAX`, mixing ALU32/ALU64 operations to force native JIT branch-conversion behavior.
- `__bpf_alu_result` computes reference results for MOV/AND/OR/XOR/LSH/RSH/ARSH/ADD/SUB/MUL/DIV/MOD. It returns false for divide or modulo by zero, which causes emitters to skip invalid cases.
- `__bpf_fill_alu_shift` and `__bpf_fill_alu_shift_same_reg` generate exhaustive shift tests across legal shift counts for 32-bit and 64-bit immediate/register forms, including source-equals-destination cases.
- `value`, `__bpf_fill_pattern`, `PATTERN_BLOCK1`, `PATTERN_BLOCK2`, and `NR_PATTERN_RUNS` form a generic operand-pattern generator around power-of-two magnitudes and sign combinations.
- ALU emitters and wrappers (`__bpf_emit_alu64_imm`, `__bpf_emit_alu32_imm`, `__bpf_emit_alu64_reg`, `__bpf_emit_alu32_reg`, plus many `bpf_fill_alu*`) generate self-checking programs for MOV, bitwise ops, shifts, ADD, SUB, MUL, DIV, and MOD.
- Register-preservation stress helpers `__bpf_fill_alu_imm_regs` and `__bpf_fill_alu_reg_pairs` check all destination/source register choices for complex ALU implementations that may lower to helper calls or calling-convention-sensitive sequences.
- Atomic helpers `__bpf_emit_atomic64`, `__bpf_emit_atomic32`, `__bpf_emit_cmpxchg64`, `__bpf_emit_cmpxchg32`, `__bpf_fill_atomic64`, `__bpf_fill_atomic32`, and `__bpf_fill_atomic_reg_pairs` generate exhaustive atomic update/fetch/xchg/cmpxchg tests, including aliasing cases across all register pairs.
- `bpf_fill_ld_imm64_magn` and `__bpf_fill_ld_imm64_bytes` generate immediate-load stress programs across magnitude and byte-pattern classes.
- `__bpf_match_jmp_cond`, `__bpf_emit_jmp_*`, and `__bpf_fill_jmp*` generate self-checking JMP/JMP32 programs for signed and unsigned conditions.
- `__bpf_fill_staggered_jumps` plus its many wrappers generate a deliberately difficult pattern of alternating forward and backward jumps. `MAX_STAGGERED_JMP_SIZE` and `NR_STAGGERED_JMP_RUNS` tune maximum size and runtime.

## Visible Test Table Contents

`static struct bpf_test tests[]` begins in this chunk and continues past it. Visible entries include:

- Classic BPF basics: `TAX`, `TXA`, arithmetic and bitwise combinations, `LD_IMM_0`, `LD_IND`, `LD_ABS`, negative/large offsets, memory spill/fill, `RET_A`, classic conditional jumps, `JSET`, and `M[]` scratch-memory tests.
- Classic skb/ancillary access: link-layer and network offsets (`SKF_LL_OFF`, `SKF_NET_OFF`), packet type, mark, rxhash, queue, protocol, VLAN tag and presence, device ifindex and hardware type, CPU, netlink attributes, payload offset, and `SKF_AD_ALU_XOR_X`.
- Classic tcpdump-derived programs: `tcpdump port 22` and `tcpdump complex`, using realistic Ethernet/IP/TCP data to exercise pcap-style filters.
- Expected classic checker failures: missing return, divide-by-zero constant, unsupported socket-filter instruction, out-of-range spill/fill, `RET X`, `LDX + RET X`, and `SKF_AD_MAX`.
- Internal/eBPF ALU and JIT basics: trivial arithmetic, multiplication edge cases, large register-combination ADD/SUB/XOR/MUL programs, MOV register and immediate behavior, 64-bit immediate load, mixed ALU sequence, and register shift behavior.
- 32-bit-only context pointer test under `CONFIG_32BIT`.
- eBPF MOV/MOVSX, ADD/SUB/MUL/DIV/MOD, signed DIV/MOD via `off=1`, AND/OR/XOR, LSH/RSH/ARSH, NEG, and immediate sign/zero-extension cases.
- Endian and byte-swap tests: `BPF_ENDIAN` from big/little endian for 16/32/64-bit widths and `BPF_BSWAP` variants, with expected values depending on CPU byte order macros.
- Memory access tests: `BPF_LDX_MEM` for byte/half/word/doubleword loads, negative and large positive offsets, unaligned positive offsets, `FLAG_LARGE_MEM` backing buffers, `BPF_LDX_MEMSX` sign-extending loads, `BPF_STX_MEM`, `BPF_ST_MEM`, and explicit stack-depth declarations.
- Atomic table tests: generated macro cases for `BPF_ADD`, `BPF_AND`, `BPF_OR`, `BPF_XOR`, `BPF_XCHG`, fetch and non-fetch modes, both `BPF_W` and `BPF_DW`; explicit `BPF_CMPXCHG` success/failure return/store/side-effect cases.
- JMP/JMP32 tests: immediate and register forms for equality, inequality, bit-set, unsigned comparisons, signed comparisons, unconditional `JA`, backward jumps, value-walk signed paths, and jumps over `BPF_LD_IMM64` pairs.
- Large generated test entries: `BPF_MAXINSNS` variants and `JMP_JA: Jump, gap, jump, ...` bind the fill helpers to table entries.
- Fragmented skb tests begin near the end: `LD_IND` byte/halfword/word in frags, mixed head/frag `LD_IND`, and visible `LD_ABS` byte/halfword/word plus mixed head/frag halfword.

## Control Flow

The visible code is mostly declarative data plus code generators. For static tests, the eventual runner will use the `aux` type to decide whether to compile classic filters or allocate/select runtime for internal programs. For generated tests, the runner must call `fill_helper` before compilation; helpers allocate instruction arrays, set `self->u.ptr.insns` and `self->u.ptr.len`, and sometimes mutate `stack_depth`.

Most generated internal programs are self-checking. They initialize registers and/or stack memory, execute the operation being tested, compare against an embedded reference value, and exit early on mismatch. Many failure paths place `0` or `__LINE__` in `R0`; successful paths usually return `1`, `0`, or a documented expected result in the table.

The table-level `test[]` array maps each test to one or more data sizes and expected return values. Classic packet tests use inline `data` and, when `FLAG_SKB_FRAG` is set, `frag_data`; `FLAG_NO_DATA` indicates tests that do not require packet payload. `FLAG_EXPECTED_FAIL` reverses compile/checker expectations and uses `expected_errcode` for the expected creation failure.

Generated pattern helpers follow a two-pass sizing/emitting pattern: emitters return a maximum instruction count when called with `insns == NULL`, then `__bpf_fill_pattern` allocates enough space and calls the emitter for every operand combination.

## State and Mutation

- The only persistent global state visible in this chunk is the static `tests[]` array and preprocessor-generated test entries.
- `fill_helper` functions mutate the corresponding `struct bpf_test` in place, especially `u.ptr`, `u.ptr.len`, `stack_depth`, and sometimes expected runtime assumptions through `test[0].result`.
- Dynamic helpers allocate kernel memory that must be released by later code outside this chunk.
- `__bpf_fill_staggered_jumps` reads `self->test[0].result` as its size parameter plus one; table entries that use it must initialize `result` coherently.
- Atomic and memory tests use BPF stack locations such as `R10 - 40`; corresponding `.stack_depth` values must remain consistent because these internal tests bypass the ordinary verifier.
- `FLAG_LARGE_MEM` entries expect the later data-generation path to provide a larger backing memory region than `MAX_DATA`.
- Endian-dependent expected results are compiled through `#ifdef __BIG_ENDIAN` or `cpu_to_*` macros rather than runtime branching.

## Dependencies

This chunk depends on Linux kernel BPF, networking, skb, device, random, highmem, and scheduler headers. It also depends on BPF core/JIT behavior implemented outside this file:

- Classic filter creation and conversion from `struct sock_filter` are not visible in this chunk.
- Internal/eBPF program allocation, runtime selection, and execution are outside this range.
- Synthetic skb construction, fragmented skb setup, large-memory test data, and test loop control are outside this range.
- Macros such as `BPF_MOVSX32_REG`, `BPF_ALU32_REG_OFF`, `BPF_ALU64_IMM_OFF`, `BPF_LDX_MEMSX`, and atomic op encodings must match the kernel BPF instruction ABI.

## Risks and Edge Cases

- Many generated programs rely on exact instruction counts and use `BUG_ON` when the generated count differs. Any macro expansion semantic change can turn a test into a kernel BUG during module initialization.
- This suite manually sets `stack_depth` for internal programs because it bypasses verifier analysis. Missing or stale stack depth can produce invalid runtime behavior.
- `__bpf_alu_result` implements the reference model for many generated tests; a bug there can make generator tests agree with an incorrect expectation.
- Immediate sign extension, ALU32 zero extension, and endian handling are frequent test themes and high-risk areas for architecture-specific JIT regressions.
- Branch conversion and staggered jump tests intentionally stress native branch offset limits. Architecture-specific JITs can fail here even when interpreter behavior is correct.
- `FLAG_LARGE_MEM` tests depend on later data allocation with enough headroom for positive offsets as large as 32768.
- Fragmented skb tests straddle the chunk boundary. Correct interpretation requires later code that constructs frags and the continuation of the test table.
- Some descriptions contain apparent copy/paste mismatches, such as `ALU64_OR_K: dst = 0x0` near a MOV test and some `JMP_JGT_K` labels for less-than tests. The instruction bodies and expected results are more authoritative than descriptions.

## Unresolved Cross-Chunk References

- The module runner functions that compile, execute, time, release, and summarize tests are after this chunk.
- The lifecycle for freeing `u.ptr.insns` allocated by fill helpers is after this chunk.
- Synthetic skb setup, `FLAG_SKB_FRAG` handling, `FLAG_LARGE_MEM` backing allocation, and metadata initialization using `SKB_*` constants are after this chunk.
- The `tests[]` table is incomplete at line 10903. It continues with `LD_ABS word mixed head/frag` and likely more classic packet-load cases.
- Module parameters, test filtering, tail-call tests, and `module_init/module_exit` are outside this chunk.


### chunk_6689b413f3ce_0002 lines 10904-15771

# Chunk Research: chunk_6689b413f3ce_0002

Source path: `sources/linux/lib/test_bpf.c`
Line range: 10904-15771

## Scope

This chunk covers the tail end of the large `tests[]` BPF test vector table, the runtime harness used to build and execute those tests, a small `skb_segment()` regression suite, the tail-call regression suite, module parameters for selecting tests, and module init/exit registration.

The chunk begins inside a fragmented `LD_ABS` test entry and ends at the module metadata. Definitions for `struct bpf_test`, `tests[]` start, helper generator functions, constants such as `MAX_INSNS`, `MAX_DATA`, `MAX_TESTRUNS`, and many BPF fill helpers are outside this chunk.

## APIs And Data Structures

- `tests[]` entries continue from line 10904 to line 14729. Entries are mostly `struct bpf_test` initializers and use classic BPF instruction macros (`BPF_STMT`, `BPF_JUMP`) and eBPF instruction macros (`BPF_ALU64_IMM`, `BPF_JMP_IMM`, `BPF_ATOMIC_OP`, etc.).
- `populate_skb(char *buf, int size)` builds a synthetic `struct sk_buff` from inline test data and initializes packet metadata such as protocol, packet type, mark, hash, VLAN fields, network header, and a shared static fake `struct net_device dev` (lines 14731-14762).
- `generate_test_data(struct bpf_test *test, int sub)` returns `NULL`, a `kmalloc()` buffer, or a populated `sk_buff`, depending on `FLAG_NO_DATA`, `FLAG_LARGE_MEM`, and `FLAG_SKB_FRAG` (lines 14764-14801).
- `release_test_data()` mirrors `generate_test_data()`, freeing `kmalloc()` buffers with `kfree()` and SKBs with `kfree_skb()` (lines 14803-14812).
- `filter_length()` and `filter_pointer()` abstract static tests from dynamically generated tests that place instructions in `tests[which].u.ptr` through `.fill_helper` (lines 14814-14836).
- `generate_filter()` creates a runnable `struct bpf_prog` either through `bpf_prog_create()` for `CLASSIC` tests or through `bpf_prog_alloc()` plus `bpf_prog_select_runtime()` for `INTERNAL` tests (lines 14838-14903).
- `release_filter()` destroys classic programs with `bpf_prog_destroy()` and internal programs with `bpf_prog_free()` (lines 14905-14917).
- `__run_one()` times repeated `bpf_prog_run()` calls with `ktime_get_ns()`, wrapping the run loop in `migrate_disable()`/`migrate_enable()` and averaging duration with `do_div()` (lines 14919-14938).
- `run_one()` iterates the subtest result table, generates per-subtest data, runs the program, compares returned values, and prints timing or mismatch information (lines 14940-14984).
- Module parameters `test_name`, `test_id`, `test_range`, and later `test_suite` select which suite and which test indices execute (lines 14986-14998 and 15623-15624).
- `build_test_skb()` and `build_test_skb_linear_no_head_frag()` construct specific GSO/frag-list SKBs for `skb_segment()` coverage (lines 15000-15112).
- `struct skb_segment_test` and `skb_segment_tests[]` describe two SKB segmentation scenarios with feature masks and builder functions (lines 15114-15135).
- `test_skb_segment_single()` and `test_skb_segment()` run the SKB segmentation suite and summarize pass/fail counts (lines 15137-15183).
- `test_bpf()` is the main `tests[]` executor. It invokes fill helpers, creates filters, frees dynamically generated instruction buffers, runs subtests, releases filters, and summarizes JIT coverage (lines 15185-15244).
- `struct tail_call_test`, tail-call flags, `TAIL_CALL()` marker macro, and `tail_call_tests[]` define a separate tail-call test suite (lines 15246-15445).
- `bpf_test_func()` is a local BPF-callable test function intended to clobber host CPU registers enough to exercise JIT save/restore behavior around BPF calls and tail-call count state (lines 15284-15300).
- `prepare_tail_call_tests()` allocates a `struct bpf_array`, builds one `bpf_prog` per tail-call test, relocates marker instructions to program-array addresses and target indices, rewrites pseudo calls to direct emitted calls, selects runtime/JIT, and stores programs in the array (lines 15457-15573).
- `test_tail_calls()` executes each prepared tail-call program, optionally using a stack-local `state` integer as program input and/or final result source (lines 15575-15621).
- `find_test_index()`, `prepare_test_range()`, and `test_bpf_init()` implement module parameter validation, suite dispatch, and cleanup of tail-call programs (lines 15626-15761).
- `module_init(test_bpf_init)`, `module_exit(test_bpf_exit)`, and module metadata register the kernel test module (lines 15763-15771).

## Test Vector Coverage In This Chunk

- Classic BPF packet-load tests cover `LD_IND` and `LD_ABS` byte/halfword/word loads, positive and negative offsets, `SKF_LL_OFF` negative-offset addressing, unaligned halfword/word loads, fragmented and non-fragmented SKBs, all-`0xff` byte patterns, and out-of-bounds behavior (lines 10904-11573).
- `LDX_MSH` tests verify that MSH loads preserve `A`, compute `X` as expected, handle negative `SKF_LL_OFF` offsets, and return zero on out-of-bounds access (roughly lines 11574-11645).
- Classic default-register tests verify initial zero state for `A` and `X` across arithmetic, division/modulo by zero behavior, and equality comparisons (roughly lines 11646-11775).
- Signed immediate comparison tests compare eBPF and classic behavior for sign-extended immediates, 64-bit immediates, masked values, and register-vs-immediate comparisons (roughly lines 11776-11863).
- `LDX_MEM_*` operand aliasing tests check byte, halfword, word, and doubleword loads where destination and base register alias (roughly lines 11864-11917).
- Macro-generated ALU clobber tests use `BPF_TEST_CLOBBER_ALU` to run immediate and register variants of ALU64/ALU32 operations against `R8` and `R9`, checking that registers are preserved across operations that some JITs may implement via helper calls (lines 11918-12059).
- Macro-generated atomic clobber tests use `BPF_TEST_CLOBBER_ATOMIC` for 64-bit and 32-bit atomic add/and/or/xor, fetch variants, exchange, and compare-exchange, validating non-clobbering of `R0`-`R9` and using stack depth 8 (lines 12060-12118).
- ALU32, ATOMIC32, CMPXCHG32, and JMP32 zero-extension tests verify that source or operand registers are not zero-extended in place as a side effect of 32-bit operations (lines 12119-12259).
- Many `.fill_helper` entries delegate exhaustive or combinatorial generation for ALU64/ALU32 immediate/register combinations, shift values, immediate magnitudes, register magnitudes, `LD_IMM64` patterns, atomic register pairs/magnitudes, and JMP/JMP32 immediate/register magnitudes (lines 12260-13954).
- Constant-decision branch tests encode comparisons that are always or never taken for boundary immediates and same-register comparisons (lines 13955-14183).
- Short relative jump tests cover offsets 0 through 4 with `FLAG_VERIFIER_ZEXT` set (lines 14184-14254).
- Long conditional jump conversion tests use fill helpers for taken/not-taken, compile-time-known always/never taken, and 32-bit vs 64-bit cases (lines 14255-14319).
- Staggered jump sequence tests use fill helpers and `NR_STAGGERED_JMP_RUNS` for unconditional, immediate, register, JMP32 immediate, and JMP32 register jump families, expecting `MAX_STAGGERED_JMP_SIZE + 1` (lines 14320-14729).

## Control Flow

- Main module initialization starts in `test_bpf_init()` (line 15713). It validates `test_suite`, assigns default suite `test_bpf` when only range/name/id selectors are supplied, prepares the selected range, then dispatches to `test_bpf()`, `test_tail_calls()`, and/or `test_skb_segment()` depending on `test_suite`.
- `prepare_test_range()` computes the valid range from the selected suite and rewrites `test_range` from `test_id` or `test_name`, or validates a caller-provided range. `exclude_test()` then applies this range uniformly in all three suites.
- In `test_bpf()`, each selected `tests[]` entry optionally invokes its `.fill_helper`; this must populate `tests[i].u.ptr.insns` and `.len` for dynamic tests. The function then creates a program, frees dynamic instruction storage immediately after creation, runs the program if creation succeeded, releases it, and updates pass/fail/JIT counters.
- `generate_filter()` splits by `TEST_TYPE_MASK`. `CLASSIC` tests go through the classic filter verifier/translator path. Expected-failure tests invert success semantics: matching `expected_errcode` returns `NULL` with `err = 0`, which `test_bpf()` counts as a pass. `INTERNAL` tests bypass normal verifier compatibility checks and directly select runtime after copying instructions into an allocated `bpf_prog`.
- `run_one()` handles multiple expected outputs per test. Subtest iteration ends on a zero `{data_size, result}` sentinel after the first slot. Each subtest owns a fresh data object and compares the final return from repeated program execution to its expected `result`.
- `test_skb_segment()` has simpler flow: for each selected SKB segmentation test, build an SKB, call `skb_segment()`, free segment list on success, free the original SKB, and record pass/fail.
- Tail-call setup is two-phase. `prepare_tail_call_tests()` first allocates and relocates all programs into a BPF array-like program table. `test_tail_calls()` then executes them by index, allowing programs to tail-call other entries by relative index. `destroy_tail_call_tests()` frees all stored programs and the table after execution or on setup failure.

## State And Ownership

- `tests[]` entries are mutable at runtime when `.fill_helper` is set: generated instructions are stored in `tests[i].u.ptr.insns` and freed in `test_bpf()` immediately after `generate_filter()` copies or consumes them (lines 15200-15211).
- `test_range` is global mutable module state. `prepare_test_range()` may rewrite it based on `test_id` or `test_name`, and all suites read it through `exclude_test()` (lines 14992-14998 and 15654-15710).
- The static fake `net_device dev` is shared across generated packet SKBs. `populate_skb()` mutates its net namespace, interface index, and type before attaching it to each SKB (lines 14731 and 14755-14758).
- For normal packet data, `generate_test_data()` allocates SKBs with `alloc_skb(MAX_DATA)` and optionally adds one page fragment containing `test->frag_data`. `release_test_data()` owns cleanup via `kfree_skb()`, which also releases attached frags.
- `FLAG_LARGE_MEM` test data uses `kmalloc(test->test[sub].data_size, GFP_KERNEL)` but this chunk does not initialize the allocated bytes before passing them to BPF execution.
- `INTERNAL` programs set `fp->aux->stack_depth` from the test entry and optionally set `fp->aux->verifier_zext` from `FLAG_VERIFIER_ZEXT`. Tail-call programs also set `fp->aux->tail_call_reachable`.
- Tail-call suite state is split between allocated `struct bpf_array *progs`, its `ptrs[]` program references, and per-run stack-local `state` integers passed as program input for tests with `FLAG_NEED_STATE`.
- `build_test_skb()` links two SKBs through `frag_list`, sets GSO metadata, adds page frags, and manually adjusts length accounting. `build_test_skb_linear_no_head_frag()` builds linear frag-list SKBs and adjusts aggregate length/data length/truesize similarly.

## Dependencies

- Kernel BPF APIs: `bpf_prog_create()`, `bpf_prog_alloc()`, `bpf_prog_size()`, `bpf_prog_select_runtime()`, `bpf_prog_run()`, `bpf_prog_destroy()`, `bpf_prog_free()`, `BPF_EMIT_CALL()`, `BPF_CALL_1()`, and BPF instruction construction macros.
- Classic/eBPF constants and macros: `CLASSIC`, `INTERNAL`, `TEST_TYPE_MASK`, `FLAG_*`, `BPF_*` instruction opcodes, registers `R0`-`R10`, `BPF_PSEUDO_CALL`, `MAX_TAIL_CALL_CNT`, `MAX_INSNS`, `MAX_SUBTESTS`, `MAX_TESTRUNS`, `MAX_DATA`, `NR_PATTERN_RUNS`, `NR_STAGGERED_JMP_RUNS`, and `MAX_STAGGERED_JMP_SIZE`.
- Dynamic fill helpers defined outside this chunk: all `bpf_fill_*` functions referenced in `.fill_helper`, including ALU, atomic, LD_IMM64, jump, long-jump, and staggered-jump generators.
- Networking APIs and state: `alloc_skb()`, `dev_alloc_skb()`, `skb_reserve()`, `skb_put()`, `__skb_put_data()`, `__skb_pull()`, `skb_reset_mac_header()`, `skb_set_mac_header()`, `skb_reset_network_header()`, `skb_set_network_header()`, `skb_add_rx_frag()`, `skb_shinfo()`, `skb_segment()`, `kfree_skb()`, `kfree_skb_list()`, `dev_net_set()`, `init_net`, protocol and GSO constants, and `netdev_features_t`.
- Memory and timing APIs: `kmalloc()`, `kfree()`, `kzalloc_flex()`, `alloc_page()`, `__free_page()`, `page_address()`, `memcpy()`, `ktime_get_ns()`, `do_div()`, and scheduler/preemption helpers `cond_resched()`, `migrate_disable()`, `migrate_enable()`.
- Local helper-call relocation depends on callable kernel symbols: `numa_node_id`, `ktime_get_ns`, `ktime_get_boot_fast_ns`, `ktime_get_coarse_ns`, `get_jiffies_64`, and local `bpf_test_func`.

## Risks And Edge Cases

- The chunk contains likely typo-style macro cleanups: `#undef BPF_JMP2_IMM_ZEXT` and `#undef BPF_JMP2_REG_ZEXT` appear after defining `BPF_JMP32_IMM_ZEXT` and `BPF_JMP32_REG_ZEXT` (lines 12224 and 12259). Because the macros are not used later in this chunk, this may be harmless, but it leaves the intended `BPF_JMP32_*` macros defined longer than expected.
- `generate_filter()` has no `default` case for unknown `test_type`. It relies on earlier constants and valid `tests[]` initializers; malformed flags could leave `fp` uninitialized before returning.
- In the `INTERNAL` branch of `generate_filter()`, if `bpf_prog_select_runtime()` returns an error after taking `fp`, the function returns `NULL` without freeing the allocated program in this chunk. Whether `bpf_prog_select_runtime()` frees on failure is an external contract.
- `FLAG_LARGE_MEM` data is allocated but not initialized in `generate_test_data()`. This is probably intentional for tests that write/read their own memory, but it is a risk if any test expects deterministic initial contents.
- `populate_skb()` rejects `size >= MAX_DATA`, so tests cannot create an SKB with exactly `MAX_DATA` linear bytes even though allocation is `MAX_DATA`. That boundary may be intentional to preserve room, but it is visible behavior.
- Fragmented SKB generation copies `MAX_DATA` bytes from `test->frag_data` into a page and then exposes `MAX_DATA` bytes as the fragment. This assumes `frag_data` storage is at least `MAX_DATA` in `struct bpf_test`, which is defined outside the chunk.
- `build_test_skb()` allocates pages and attaches them as fragments. After `skb_add_rx_frag()`, page ownership transfers to the SKB; the error path frees only pages that were not attached yet. This is correct only if no later failure is introduced after attachment without freeing the corresponding SKB.
- `prepare_tail_call_tests()` computes instruction length by scanning for the first zero-coded instruction and skips the second half of `BPF_LD_IMM64`. It relies on test snippets being zero-filled after real instructions and not using a meaningful all-zero instruction before the end.
- Tail-call relocation writes raw kernel pointer bits into `BPF_LD_IMM64` immediates and uses `struct bpf_array` as the program array backing object. This is test-only behavior and depends on internal layout and BPF tail-call implementation expectations.
- Pseudo-call relocation replaces unsupported or out-of-range emitted calls with `BPF_JMP_A(0)` when the emitted relative call cannot reach the target. That turns a call into a NOP-like skip, preserving test execution but reducing clobber coverage on such architectures/configurations.
- `test_tail_calls()` prints `PASS` without a trailing newline in the per-test `pr_cont()` call, unlike some other suite output paths. Subsequent `pr_info()` summary still prints a newline.

## Unresolved Cross-Chunk References

- The beginning of the partially visible test at lines 10904-10906 is in the previous chunk, including its description and full initializer context.
- `struct bpf_test`, `tests[]` declaration, test field layout, `MAX_*` constants, `FLAG_*` values, `TEST_TYPE_MASK`, and packet metadata constants (`SKB_TYPE`, `SKB_MARK`, `SKB_HASH`, `SKB_QUEUE_MAP`, `SKB_VLAN_TCI`, `SKB_DEV_IFINDEX`, `SKB_DEV_TYPE`) are defined before this chunk.
- All dynamic `.fill_helper` implementations referenced from lines 12260-14729 are outside this chunk. Their allocation behavior, generated instruction lengths, and expected semantics must be verified in earlier chunks.
- The macro-generated tests depend on BPF instruction macros and register aliases from kernel headers or earlier includes outside this chunk.
- Correctness of classic expected failures depends on the verifier behavior behind `bpf_prog_create()` and the `expected_errcode` values in individual entries.
- Tail-call behavior depends on `struct bpf_array` layout, tail-call map semantics, `MAX_TAIL_CALL_CNT`, and `bpf_prog_select_runtime()` behavior outside this chunk.
- Module load/unload behavior depends on the surrounding Kbuild/module context, include list, and whether this test file is built as a module or built-in.

