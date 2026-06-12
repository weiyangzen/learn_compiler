# Research: sources/linux/net/wireless/michael-mic.c

## Purpose
Implements the Michael MIC algorithm used by TKIP, generating an 8-byte message integrity code over an IEEE 802.11 data frame pseudo-header and payload.

## Important APIs/Data Structures
The exported GPL API is `michael_mic(const u8 *key, struct ieee80211_hdr *hdr, const u8 *data, size_t data_len, u8 *mic)`. Internal state is `struct michael_mic_ctx` with 32-bit `l` and `r` words. `michael_block()` performs the core mixing round; `michael_mic_hdr()` initializes state from the 64-bit key and processes DA, SA, and QoS TID pseudo-header fields.

## Control Flow
The public function initializes the MIC context from header/key, processes full 4-byte payload blocks little-endian, builds the final partial block with `0x5a` padding semantics, processes one zero block, and writes `l` and `r` little-endian to the output buffer.

## Dependencies
Depends on IEEE 802.11 header accessors, unaligned little-endian helpers, rotation helpers, and kernel export infrastructure.

## Integration Points
Consumed by wireless security code that needs TKIP MIC calculation. It is built into `cfg80211.o` per the wireless Makefile and exported for GPL users.

## Risks
Michael MIC is a legacy TKIP primitive with known cryptographic weakness; this implementation should be treated as compatibility code rather than modern security. Correctness is sensitive to byte order, QoS TID extraction, and exact padding. The function assumes caller-provided buffers are valid and large enough for an 8-byte MIC.

## Test/Build Signals
Builds into cfg80211. Validation should use published TKIP/Michael test vectors, QoS and non-QoS headers, payload lengths across every modulo-4 remainder, and unaligned input buffers.
