# Research: sources/linux/net/xfrm/xfrm_ipcomp.c

## Purpose
`xfrm_ipcomp.c` implements the IP Payload Compression Protocol transform for XFRM. It compresses outbound payloads above a configured threshold, decompresses inbound IPComp payloads, and supports asynchronous compression API completion.

## Important APIs/data structures
- `struct ipcomp_data` stores the compression threshold and `crypto_acomp` transform.
- `struct ipcomp_skb_cb` overlays skb control data with the active `acomp_req`.
- `ipcomp_input()` removes the IPComp header and starts decompression.
- `ipcomp_output()` compresses or passes through outbound payloads.
- `ipcomp_init_state()` validates and initializes per-state compression data.
- `ipcomp_destroy()` releases the crypto transform and state data.

## Control flow
Input validates the IPComp header, clears checksum state, pulls the header, builds scatterlists, and calls `crypto_acomp_decompress()`. Completion updates skb fragments and resumes XFRM input with the original next header. Output skips compression below the algorithm threshold; otherwise it builds a compression request, emits an IPComp header on completion, changes the previous protocol byte to `IPPROTO_COMP`, and resumes XFRM output. Both paths handle `-EINPROGRESS` for async crypto.

## Dependencies
The file depends on the async compression crypto API, scatterlists, skb fragment manipulation, IPComp header definitions, XFRM algorithm lookup, and XFRM input/output resume functions.

## Integration points
Transform type implementations call these exported helpers from protocol-specific IPComp code. XFRM state setup uses `ipcomp_init_state()`, which gets compression thresholds from `xfrm_calg_get_byname()` in `xfrm_algo.c`.

## Risks
Scatterlist and fragment accounting are delicate: decompression changes skb length, data_len, truesize, and fragment list contents. Async callbacks must resume the correct XFRM path and free requests exactly once. IPComp is incompatible with encapsulation in this implementation.

## Test/build signals
Build with `CONFIG_XFRM_IPCOMP` and compression algorithms such as deflate. Runtime signals include successful SA creation only with a compression algorithm, no compression below threshold, valid IPComp header generation, decompression back to the original next header, async completion, and clean state destroy.
