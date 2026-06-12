# Research: sources/linux/tools/testing/selftests/bpf/progs/test_check_mtu.c

## Purpose

This XDP/TC selftest validates `bpf_check_mtu` behavior across packet sizes, delta adjustments, input length modes, and segmentation flags.

## Important APIs/Data Structures

- Functions/program labels: `xdp_use_helper_basic`, `xdp_use_helper`, `xdp_exceed_mtu`, `xdp_minus_delta`, `xdp_input_len`, `xdp_input_len_exceed`, `tc_use_helper`, `tc_exceed_mtu`, `tc_exceed_mtu_da`, `tc_minus_delta`, `tc_input_len`, `tc_input_len_exceed`, `tc_chk_segs_flag`.
- BPF helpers/kfunc calls: `bpf_check_mtu`.
- Important structs/types referenced or declared include `xdp_md`, `__sk_buff`.
- Global state used as selftest signals includes `GLOBAL_USER_MTU`, `GLOBAL_USER_IFINDEX`.

## Control Flow

- Each XDP or TC program calls `bpf_check_mtu` with a different combination of input length, delta, flags, and expected return path, then returns a simple verdict for harness comparison.

## Dependencies

- Direct includes: `linux/bpf.h`, `bpf/bpf_helpers.h`, `linux/if_ether.h`, `stddef.h`, `stdint.h`, `errno.h`.
- Runtime helper/kfunc dependencies: `bpf_check_mtu`.
- Depends on networking context types and packet/socket helper availability for the declared program type.

## Integration Points

- Libbpf discovers this file through its section names: `license`, `xdp`, `tc`.

## Risks

- Packet pointer invalidation after helpers such as pull/adjust operations requires revalidation before later packet access.
- Socket/conntrack references must be released on every path that acquires them.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: packet verdicts, socket/storage map state, helper return codes, and reference cleanup determine test success.
