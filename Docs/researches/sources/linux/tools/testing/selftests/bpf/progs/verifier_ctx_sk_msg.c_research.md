# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_ctx_sk_msg.c

## Purpose
This verifier suite checks allowed and disallowed direct accesses to `struct sk_msg_md` context fields. It covers socket metadata reads, size and offset fields, invalid context offsets, and packet-style data access rules for sk_msg programs.

## Important APIs/Data Structures
All programs are naked assembly under sk_msg-oriented sections and access fields such as `family`, IPv4/IPv6 addresses, ports, `size`, and packet data pointers. The file uses `BPF_F_ANY_ALIGNMENT` on selected unaligned cases.

## Control Flow
Most tests load a field from the context at a fixed offset and return it, expecting verifier success. Rejection cases access outside the valid ctx range, read or write packet data through invalid sk_msg paths, or attempt direct packet access not allowed for this context.

## Dependencies
It depends on BPF UAPI context layout, libbpf helper macros, and `bpf_misc.h`. The expected results depend on verifier knowledge of sk_msg ctx fields and program-type-specific packet access permissions.

## Integration Points
The file integrates with the verifier harness through expected load outcomes and diagnostic strings. Its section annotations ensure the verifier applies sk_msg context rules rather than tc/xdp packet rules.

## Risks
Any change to `sk_msg_md` field layout or allowed access policy can affect offsets and expected messages. Alignment handling is also sensitive because some tests explicitly loosen alignment requirements.

## Test/Build Signals
Successful tests are accepted field reads with expected returns. Failure signals include invalid ctx access, invalid packet read/write attempts, and rejected direct packet access for sk_msg programs.
