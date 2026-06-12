# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-pip.h

## Purpose
This header is the high-level software interface to the Packet Input Processing unit. It wraps the raw `cvmx-pip-defs.h` CSR definitions in enums, status structures, a custom packet-header format, and inline helpers for common configuration and statistics tasks.

## Important APIs/data structures
- Error enums `cvmx_pip_l4_err_t`, `cvmx_pip_ip_exc_t`, and `cvmx_pip_rcv_err_t` normalize parser and receive error codes that appear in work queue entries.
- `cvmx_pip_err_t` is a union view over those code spaces.
- `cvmx_pip_port_status_t` is the public aggregate returned by `cvmx_pip_get_port_status()`.
- `cvmx_pip_pkt_inst_hdr_t` defines the optional PIP instruction header prepended by external hardware, including parse mode, skip length, POW QoS/group/tag metadata, and storage hints.
- `cvmx_pip_config_port()` writes `CVMX_PIP_PRT_CFGX` and `CVMX_PIP_PRT_TAGX`.
- `cvmx_pip_config_vlan_qos()` and `cvmx_pip_config_diffserv_qos()` program the QoS lookup tables.
- `cvmx_pip_get_port_status()` reads many per-port counters and optionally clears them.
- `cvmx_pip_config_crc()` programs the PIP CRC engine on supported models.
- `cvmx_pip_tag_mask_clear()` and `cvmx_pip_tag_mask_set()` manage the byte-selection masks used by PIP tag-generation modes.

## Control flow
- Port setup flow is minimal: `cvmx_pip_config_port()` writes the port parse config CSR first and the tag config CSR second.
- QoS mapping helpers zero a temporary union, fill only the `qos` field, and write the corresponding VLAN or diffserv table entry.
- `cvmx_pip_get_port_status()` first programs `CVMX_PIP_STAT_CTL.rdclr`, then reads `STAT0` through `STAT9` plus inbound packet/octet/error counters, translates those individual register fields into the public `cvmx_pip_port_status_t`, and finally applies a pass-1 hardware errata workaround that reconstructs dropped packet/octet counts from inbound totals.
- `cvmx_pip_config_crc()` is gated by a model check and writes both CRC control and initialization vector registers only on CN38XX/CN58XX hardware.
- `cvmx_pip_tag_mask_clear()` loops over 16 tag-mask bytes per mask bank and clears each entry.
- `cvmx_pip_tag_mask_set()` walks byte-by-byte across the requested range, reads the existing tag-mask CSR entry, sets the bit corresponding to the selected packet byte, and writes the entry back.

## Dependencies
- Includes `cvmx-wqe.h`, `cvmx-fpa.h`, and `cvmx-pip-defs.h`.
- Assumes global CSR helpers such as `cvmx_read_csr`, `cvmx_write_csr`, and model-detection helpers like `cvmx_octeon_is_pass1()` and `OCTEON_IS_MODEL(...)`.
- Relies on POW/work-queue concepts through the packet instruction header and the tag/group configuration semantics.

## Integration points
- Consumed by ingress pipeline initialization code to set parser behavior and tag steering per input port.
- Feeds work queue entry interpretation in code that decodes `err_code` values.
- Integrates with system monitoring through `cvmx_pip_get_port_status()`.
- The tag-mask helpers are a direct bridge between packet-layout knowledge in protocol code and the low-level tag-generation CSRs from `cvmx-pip-defs.h`.

## Risks
- The status helper has hidden side effects when `clear` is nonzero; callers must not expect pure reads.
- The pass-1 errata workaround can hide hardware differences and should not be generalized to newer parts.
- Tag-mask programming is byte-granular and read-modify-write based, so concurrent updates from multiple contexts would race.
- `cvmx_pip_config_crc()` silently does nothing on unsupported models; callers need to know that absence of effect is expected.

## Test/build signals
- Build signal: consumers need the full Octeon CSR/model environment; missing model macros or CSR helpers will break this header.
- Runtime signal: correct QoS queue selection, correct POW group/tag assignment, and believable per-port counters validate the helper flows.
- Regression signal: if drop statistics look wrong only on pass-1 hardware, the errata logic in `cvmx_pip_get_port_status()` is a focal point.
