# Research: sources/linux/tools/perf/util/intel-pt-decoder/intel-pt-pkt-decoder.h

## Purpose
This header declares the byte-level Intel PT packet decoder interface. It identifies packet types, packet sizes/status codes, PSB constants, packet context rules, and formatting helpers.

## Important APIs/Data Structures
Constants include `INTEL_PT_PKT_DESC_MAX`, `INTEL_PT_NEED_MORE_BYTES`, `INTEL_PT_BAD_PACKET`, `INTEL_PT_PSB_STR`, `INTEL_PT_PSB_LEN`, `INTEL_PT_PKT_MAX_SZ`, and `INTEL_PT_VMX_NR_FLAG`. `enum intel_pt_pkt_type` covers PAD, TNT, TIP variants, TSC, TMA, MODE, MTC, FUP, CYC, VMCS, PSB/PSBEND, CBR, TraceSTOP, PIP, OVF, MNT, PTWRITE, EXSTOP, MWAIT, power packets, block packets, CFE, and EVD. `struct intel_pt_pkt` stores type, count, and payload. `enum intel_pt_pkt_ctx` tracks block context needed to disambiguate BIP packets from TNT.

## Control Flow
Callers repeatedly call `intel_pt_get_packet()` with a buffer and context pointer. On success, the function fills `struct intel_pt_pkt`, advances context via `intel_pt_upd_pkt_ctx()`, and returns consumed bytes. Callers can use `intel_pt_pkt_name()` and `intel_pt_pkt_desc()` for diagnostics.

## Dependencies
The header depends only on size and integer types. The implementation supplies endian-aware decoding and context updates.

## Integration Points
The main Intel PT decoder uses this as its packet stream parser. The logging layer uses packet names and descriptions. Snapshot overlap and fast-forward helpers also parse PSB/TSC packets through this interface.

## Risks
Packet context is required for BIP decoding; callers that fail to preserve `enum intel_pt_pkt_ctx` across packet calls can misdecode block packets. Status codes are negative decoder-specific values, not normal errno. Packet enum changes must remain synchronized with names and descriptions.

## Test/Build Signals
Tests should cover each packet type, short buffers returning `INTEL_PT_NEED_MORE_BYTES`, invalid encodings returning `INTEL_PT_BAD_PACKET`, BIP context transitions around BBP/BEP, PSB matching, and human-readable descriptions.
