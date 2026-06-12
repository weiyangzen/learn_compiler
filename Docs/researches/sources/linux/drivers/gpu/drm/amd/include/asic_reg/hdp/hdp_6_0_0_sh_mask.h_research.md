# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_6_0_0_sh_mask.h

## Purpose
This generated AMDGPU register header defines HDP 6.0.0 bit shifts and masks for the `hdp_hdpdec` block. It is the field-level companion to the HDP 6.0.0 offset header, allowing driver code to pack and decode 32-bit register values without hard-coding bit positions.

## Important APIs/Data Structures
- Non-surface aperture fields describe low and high base address bits, swap mode, and VMID.
- Surface and non-surface flag fields expose read/write flags and matching clear bits.
- `HDP_HOST_PATH_CNTL__*` controls write-combine enablement, 64-byte write-combine mode, write/read stall timers, timer preload behavior, and surface disablement.
- `HDP_MISC_CNTL__*` covers idle hysteresis, write-count scaling, early write acknowledgements, simultaneous read/write behavior, read buffer watermark, NACK/FED enablement, and MMHUB write burst controls.
- `HDP_MEM_POWER_CTRL__*`, `HDP_MMHUB_CNTL__*`, `HDP_VERSION__*`, and `HDP_CLK_CNTL__*` define power-management, request-attribute, version, and clock-control fields.
- `HDP_MEMIO_*` fields define send/op/byte-enable/strobe/address/VF/VFID controls, status/error bits, and full-width data fields for indirect memory I/O.
- XDP definitions cover direct-to-HDP flush request fields, BAR update fields, reserved direct slots, P2P mailbox addresses, HDP mailbox and memory-client attributes, host configuration, IPH P2P read controls, P2P BAR entries, flush counters, busy bits, sticky status, BAR address high bits, framebuffer-base, and MMHUB error bits.

## Control Flow
Driver code uses these macros inside register programming sequences. It composes control words for host-path, miscellaneous, power, and XDP configuration registers, writes them to offsets from `hdp_6_0_0_offset.h`, then polls status and error fields. For MEMIO, callers typically set address/data/control fields, trigger a send or strobe, and inspect `HDP_MEMIO_STATUS` fields for completion or error.

## Dependencies
This header has no direct include dependencies. It depends on the HDP 6.0.0 register layout and should be used with `hdp_6_0_0_offset.h`; using these masks with another version's offsets risks decoding or programming the wrong fields. It also assumes conventional AMDGPU bitfield helpers that apply mask-and-shift operations.

## Integration Points
- HDP 6.0.0 initialization paths that configure host access behavior, MMHUB attributes, clocks, and power controls.
- Memory aperture and VM setup that uses non-surface base, VMID, swap, and BAR fields.
- MEMIO helper paths for indirect reads and writes.
- XDP direct-to-HDP flush, P2P BAR, mailbox, and host-configuration paths.
- Diagnostic code that decodes version, outstanding requests, MEMIO errors, XDP busy/sticky state, and MMHUB response/NACK/FED errors.

## Risks
- Many fields share names with HDP 5.2.1 and 7.0.0, but the safe pairing is still version-specific.
- The 6.0.0 `HDP_MISC_CNTL` field set does not include every later-version bit, so callers must not assume newer masks exist.
- Full-width reserved masks for XDP direct slots are placeholders and should not be used as evidence of supported software-visible state.
- The macros do not enforce read-only, write-one-to-clear, or reserved-bit preservation rules; callers must implement proper read-modify-write behavior.
- VF and VFID fields in MEMIO control are security-sensitive in virtualized paths because mispacking can target the wrong function context.

## Test/Build Signals
Useful build signals are successful compilation of HDP 6.0.0 driver code and no missing field macros during ASIC support builds. Runtime signals include stable host-path access, MEMIO completion without write/read error bits, expected version decoding, clean XDP flush and P2P BAR behavior, and accurate MMHUB error reporting in register dumps.
