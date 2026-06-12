# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-wqe.h

## Purpose
`cvmx-wqe.h` defines the in-memory layout of Octeon work queue entries. It centralizes packet metadata, tag/group/QoS fields, receive error/status decoding, and packet data staging so POW/IPD/PIP-facing code can share a consistent WQE view.

## Important APIs/data structures
- `cvmx_pip_wqe_word2` is the largest metadata union. It contains:
  - IP-path decode fields (`bufs`, `ip_offset`, VLAN fields, port/ring info, protocol/error flags).
  - Alternate non-IP interpretation with ARP/RARP and receive-error classifications.
  - A `cn68xx` variant that stores `port` in word2 rather than word1.
- `union cvmx_wqe_word0` and `union cvmx_wqe_word1` describe the first two 64-bit words, with family-specific layouts for CN38XX vs CN68XX-era hardware.
- `struct cvmx_wqe` combines the words, a `cvmx_buf_ptr packet_ptr`, and a 96-byte inline packet-data area into one cache-line-aligned object.
- Accessor helpers `cvmx_wqe_get_port/set_port`, `get_grp/set_grp`, and `get_qos/set_qos` abstract family differences using `octeon_has_feature(OCTEON_FEATURE_CN68XX_WQE)`.

## Control flow
- The header itself does not move WQEs through the system; it describes the object that hardware fills and POW hands to software.
- Runtime accessor flow is feature-gated: on CN68XX-like systems the helper reads/writes one field layout, otherwise it falls back to the CN38XX-era layout.
- Packet-processing code typically receives a `struct cvmx_wqe *`, inspects words 1-2 and `packet_ptr`, then acts on tag/group/QoS fields or updates them through the helpers before resubmission.

## Dependencies
- Includes `cvmx-packet.h` for `cvmx_buf_ptr`.
- Depends on `octeon-feature.h` feature predicates and `CVMX_CACHE_LINE_ALIGNED` from `cvmx.h`.

## Integration points
- Core integration surface for POW (`cvmx-pow.h`), packet input/decode logic, and any code that requeues or retags work.
- The helper API isolates hardware-format drift across Octeon families.

## Risks
- The WQE layout is family-sensitive; direct field access without the feature helpers can break on CN68XX-style formats.
- Many flags are meaningful only under specific conditions (`not_IP`, `rcv_error`, `is_frag`), so readers must respect the documented decode rules.
- Hardware and software both write parts of the structure, making stale assumptions about ownership dangerous.

## Test/build signals
- Header-only structure and inline accessors; build correctness depends on matching dependent type definitions and feature macros.
- Runtime validation would require packet ingress paths on Octeon hardware. None were executed here.
