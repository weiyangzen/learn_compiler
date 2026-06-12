# Research: sources/linux/kernel/bpf/check_btf.c

## Purpose

`check_btf.c` validates BPF program BTF metadata supplied at load time: function info, line info, and CO-RE relocation records. It also enforces extra restrictions on abnormal-return instructions in subprograms when BTF function return types are unavailable or unsuitable.

## Important APIs/Data Structures

- `bpf_check_btf_info_early()`: obtains program BTF by fd and performs early function-info validation before full subprogram layout checks.
- `bpf_check_btf_info()`: validates function info against verifier-discovered subprogram layout, validates line info, and applies CO-RE relocations.
- `check_btf_func_early()` and `check_btf_func()`: copy and validate `struct bpf_func_info` records and derive `func_info_aux` plus subprogram names.
- `check_btf_line()`: copies and validates `struct bpf_line_info`, records per-subprogram `linfo_idx`, and stores `prog->aux->linfo`.
- `check_core_relo()`: copies each `struct bpf_core_relo`, validates instruction offsets, and calls `bpf_core_apply()`.
- `check_abnormal_return()`: rejects `LD_ABS` and tail calls in non-main subprograms when BTF requirements are not met.

## Control Flow

Early validation returns immediately if no func or line info exists, after checking abnormal returns. Otherwise it fetches userspace BTF via `prog_btf_fd`, rejects kernel BTF, stores it in `prog->aux->btf`, and copies function info records. Each early function record must have a valid size, zero tail padding, strictly increasing instruction offsets with the first at zero, and a valid BTF function type whose target is a function prototype.

Final validation requires the number of function records to match `env->subprog_cnt`. Each record's `insn_off` must match the verifier's subprogram start. The function prototype return type is inspected; non-main subprograms containing `LD_ABS` or tail calls must have a scalar/small-int or enum return type. The subprogram name is copied from BTF.

Line validation copies records with tail-zero checks, enforces strictly increasing instruction offsets within `prog->len`, rejects offsets pointing at empty instruction slots, checks file and line string offsets, and requires each subprogram start to have line info. CO-RE relocation validation is per-record and immediately applies each relocation to `prog->insnsi[insn_off / 8]`.

## Dependencies

The file depends on BPF verifier state, BTF type lookup helpers, BPF pointer-copy helpers, user argument tail-zero checking, and CO-RE relocation support. It relies on prior verifier discovery of `env->subprog_info[*]` fields such as `start`, `has_ld_abs`, and `has_tail_call`.

## Integration Points

Validated metadata is stored in `prog->aux->btf`, `prog->aux->func_info`, `prog->aux->func_info_cnt`, `prog->aux->func_info_aux`, `prog->aux->linfo`, and `prog->aux->nr_linfo`. Subprogram entries receive BTF names and line-info indices. `core.c` later uses line info for JITed line mapping and stack symbolization, while verifier and loader error handling use the precise validation messages.

## Risks

Record-size compatibility is sensitive: smaller userspace records are accepted only with zero tail checks, and nonzero tails update the expected size back to userspace. CO-RE relocations are applied one at a time to program instructions, so partial application can happen before a later relocation fails. Abnormal-return validation depends on accurate subprogram flags collected before BTF checks. Line-info validation requires a record for every subprogram start, which can reject otherwise valid code with incomplete debug metadata.

## Test/Build Signals

Tests should cover missing BTF with abnormal-return subprograms, invalid record sizes, nonzero tails, bad type ids, unsorted or mismatched function offsets, function count mismatch, non-scalar returns with tail calls or `LD_ABS`, invalid line offsets and strings, missing line info for subprograms, and CO-RE relocation offset bounds. Build signals require BTF and CO-RE support definitions used by the verifier.
