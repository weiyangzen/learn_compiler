# Research: sources/linux/net/netfilter/ipvs/ip_vs_pe_sip.c

## Purpose

`ip_vs_pe_sip.c` implements the SIP persistence engine named `sip`. It extracts the SIP Call-ID from UDP payloads and uses it as persistence data so related SIP messages can map to the same IPVS template.

## Important APIs/Data Structures

- `get_callid()` uses conntrack SIP parsing to locate and validate a Call-ID header.
- `ip_vs_sip_fill_param()` parses an skb and stores Call-ID bytes in `ip_vs_conn_param.pe_data`.
- `ip_vs_sip_ct_match()` compares connection parameters to an existing template.
- `ip_vs_sip_hashkey_raw()` hashes Call-ID persistence data.
- `ip_vs_sip_show_pe_data()` exposes stored persistence bytes.
- `ip_vs_sip_conn_out()` creates outbound connections only for UDP SIP traffic.
- `ip_vs_sip_pe` is the registered `struct ip_vs_pe`.

## Control Flow

When the persistence engine fills connection parameters, it parses the IP header, rejects non-UDP traffic, linearizes the skb, and searches the SIP payload for a Call-ID. It rejects too-large Call-IDs and malformed line termination. On success it copies the Call-ID into `pe_data` and records its length. Template matching then compares address, virtual endpoint, protocol, template flag, and exact Call-ID bytes. Hashing uses `jhash()` over the Call-ID with the IPVS table hash key.

Module initialization registers the PE; cleanup unregisters and waits for RCU readers with `synchronize_rcu()`.

## Dependencies

- Uses `<linux/netfilter/nf_conntrack_sip.h>` for `ct_sip_get_header()`.
- Depends on IPVS persistence engine, connection parameter, template, and new outbound connection APIs.
- Uses skb linearization because SIP header parsing operates on contiguous payload bytes.

## Integration Points

- Services configured with SIP persistence can resolve this engine through `ip_vs_pe.c`.
- Connection lookup and sync code use the PE callbacks for template matching, hashing, display, and outbound connection creation.
- The engine falls back to default persistence behavior by leaving `pe_data` unset on parse failure.

## Risks

- Only UDP SIP is supported; TCP or TLS SIP traffic is ignored by this engine.
- `skb_linearize()` can fail and has performance cost.
- The parser depends on conntrack SIP header parsing and accepts CR, LF, or CRLF line termination.
- Call-IDs longer than `IP_VS_PEDATA_MAXLEN` are rejected.

## Test/Build Signals

- Builds when SIP persistence helper support and nf_conntrack SIP headers are available.
- Tests should feed valid and malformed UDP SIP payloads, verify Call-ID extraction, template hit/miss behavior, and fallback when no Call-ID is present.
- Debug builds log extracted Call-ID data and template match results.
