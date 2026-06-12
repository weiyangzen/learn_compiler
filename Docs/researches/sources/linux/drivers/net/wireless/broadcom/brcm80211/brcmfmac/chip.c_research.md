# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/chip.c

## Purpose
Implements Broadcom/Cypress chip discovery and core control for brcmfmac bus drivers. It recognizes SB and AI backplanes, enumerates cores, derives chip/common/PMU/RAM metadata, and provides routines to place ARM/D11/memory cores into passive or active firmware execution states.

## Important APIs/data structures
Public entry points include `brcmf_chip_attach`, `brcmf_chip_detach`, `brcmf_chip_get_core`, `brcmf_chip_get_d11core`, `brcmf_chip_get_raminfo`, `brcmf_chip_set_passive`, `brcmf_chip_set_active`, `brcmf_chip_sr_capable`, `brcmf_chip_name`, and `brcmf_chip_enum_base`. Internal `struct brcmf_chip_priv` wraps `struct brcmf_chip`, bus callbacks, core list, and function pointers for SB versus AI core operations. `struct brcmf_core_priv` adds wrapbase, list linkage, and back-pointer to the chip.

## Control flow
Attach validates bus callbacks, prepares the bus, reads chipcommon `chipid`, selects SB or AI operations, enumerates cores, validates CPU/RAM presence, forces passive state, optionally runs bus reset, computes RAM information, reads chipcommon/PMU capabilities, then calls bus-specific setup. Active/passive transitions dispatch by ARM core type: CM3, CR4, or CA7. AI enumeration walks DMP EROM descriptors to add cores and wrappers; legacy SB chips use fixed core addresses.

## Dependencies
Uses Linux BCMA/SSB register definitions, `chipcommon.h`, `soc.h`, `brcm_hw_ids.h`, `brcmu_utils.h`, delay helpers, and bus-supplied `brcmf_buscore_ops` MMIO callbacks.

## Integration points
SDIO/USB/PCIe bus implementations call this during low-level probe to learn chip identity, RAM layout, PMU state, and to halt or release firmware CPUs. Firmware loaders and bus download paths depend on `ramsize`, `rambase`, and save/restore capability.

## Risks
Register sequencing is hardware-sensitive; incorrect core reset flags can wedge chips. DMP descriptor parsing silently skips malformed components, so new backplanes need careful validation. RAM base tables are chip-id specific. Several duplicate lines in this snapshot suggest source corruption and would need compile validation.

## Test/build signals
Build coverage comes from `CONFIG_BRCMFMAC` bus drivers. Runtime signals are probe logs for chip name, core list, RAM size/base, PMU caps, and failures such as missing CPU/RAM cores or unknown RAM base.
