# Research: sources/linux/arch/mips/lantiq/xway/prom.c

## Purpose
- Implements XWAY-family SoC detection by decoding the MPS chip ID into a common `ltq_soc_info` descriptor.

## Important APIs/Data Structures
- `ltq_soc_detect(struct ltq_soc_info *i)` is the sole exported hook.
- It maps many chip IDs onto names and type codes such as Danube, Twinpass, Amazon_SE, AR9/GR9, VR9/VRX220, AR10, and GRX390.

## Control Flow
- The function reads `LTQ_MPS_CHIPID`, extracts part and revision fields, formats the revision string as `1.<rev>`, and selects the name/type/compatible tuple with a large switch statement.
- Amazon SE explicitly panics when `CONFIG_PCI` is enabled because that combination is unsupported.

## Dependencies
- Depends on `lantiq_soc.h` chip ID and type constants plus the shared `../prom.h` descriptor structure.

## Integration Points
- Feeds the common Lantiq PROM layer so later init can choose the right clock and PMU behavior based on `soc_info.type` and `soc_info.compatible`.

## Risks
- Unknown IDs hit `unreachable()`, so support for new revisions must be added before booting them.
- The Amazon-SE-with-PCI panic encodes a hard platform policy that can surprise a misconfigured build very early.

## Test/Build Signals
- Runtime confirmation is the final `SoC:` string produced by common PROM code.
- There are no local tests beyond successful boot on supported chip IDs.
