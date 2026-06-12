# Research: sources/linux/tools/testing/selftests/bpf/progs/test_cls_redirect.h

## Purpose

This classifier redirect selftest implements packet parsing, socket lookup, MTU checks, checksum updates, encapsulation, and redirect decisions for the cls_redirect test family.

## Important APIs/Data Structures

- Important structs/types referenced or declared include `gre_base_hdr`, `guehdr`, `unigue`, `ethhdr`, `iphdr`, `udphdr`.
- Compile-time configuration/macros visible in the file include `offsetof`.

## Control Flow

- This file contributes packet-header structures or subprogram inclusion to the cls_redirect implementation; runtime control flow is driven by the companion classifier source that includes it.

## Dependencies

- Direct includes: `stdbool.h`, `stddef.h`, `stdint.h`, `string.h`, `linux/if_ether.h`, `linux/in.h`, `linux/ip.h`, `linux/ipv6.h`, `netinet/udp.h`.
- Depends on networking context types and packet/socket helper availability for the declared program type.

## Integration Points

- Integrates with the cls_redirect packet tests and, where present, shared header/subprogram files in this same listed file set.

## Risks

- Packet pointer invalidation after helpers such as pull/adjust operations requires revalidation before later packet access.
- Socket/conntrack references must be released on every path that acquires them.

## Test/Build Signals

- Build signal: the BPF object must compile with clang for the declared sections and emit BTF/relocation data expected by selftests.
- Load signal: libbpf should load the object and create maps/programs corresponding to the section metadata without unexpected verifier diagnostics.
- Runtime signal: packet verdicts, socket/storage map state, helper return codes, and reference cleanup determine test success.
