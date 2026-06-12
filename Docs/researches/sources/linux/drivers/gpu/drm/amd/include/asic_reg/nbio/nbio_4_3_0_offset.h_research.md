# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_565a3f5acadc_0001: lines 1-2671
- chunk_ffafe8606dfb_0002: lines 2672-4991
- chunk_ff284c0f3867_0003: lines 4992-7551
- chunk_f0fe7dbb3685_0004: lines 7552-10004
- chunk_6cbffd6ee911_0005: lines 10005-12435
- chunk_3e1ec2f6dfbf_0006: lines 12436-14910
- chunk_4a3070c621e1_0007: lines 14911-17355
- chunk_e1976eb9a9bc_0008: lines 17356-17381

## Synthesized Findings

### chunk_565a3f5acadc_0001 lines 1-2671

# Chunk Research: chunk_565a3f5acadc_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 1-2671

## Scope

This chunk is the opening slice of the generated AMD NBIO 4.3.0 register-offset header. It contains the AMD MIT-style license, opens the `_nbio_4_3_0_OFFSET_HEADER` include guard, and defines register/config-space address constants for NBIO, BIF, RCC, GDC, PF, and VF register blocks.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, executable statements, or runtime branches. The chunk defines `reg*` MMIO-style offsets with matching `*_BASE_IDX` selectors, then begins a `cfg*` PCIe configuration-space block that uses full 64-bit-looking absolute constants and does not use `*_BASE_IDX` companions.

Visible address-block coverage includes:

- `nbio_nbif0_bif_bx_SYSDEC`: PCIe indirect index/data registers, BIOS/SBIOS/driver/FW scratch registers, BIF interrupt controls, GFX MMIOREG CAM entries, and scratch ranges.
- Downstream, downstream-port, endpoint, PF, and BIF decode blocks: `RCC_DWN`, `RCC_DWNP`, `RCC_EP`, `BIF_BX_PF0`, `BIF_BX0`, and `RCC_DEV0_0` control/status registers.
- MSI-X and strap blocks: PF `RCC_DEV0_EPF0_GFXMSIX_*`, `RCC_STRAP0_*`, and repeated VF `GFXMSIX_*` definitions.
- GDC block: SHUB interface and NBIF/GDC miscellaneous controls.
- VF0 through VF15 repeated register maps for BIF PF/VF decode, system PF/VF decode, RCC PF/VF decode, and BIFDEC2 MSI-X vectors.
- The start of `nbio_pcie0_pswuscfg0_cfgdecp`, ending at `cfgPSWUSCFG0_0_PCIE_MC_RCV0`.

## APIs And Data Defined

- The public API is macro constants consumed by AMDGPU code and generated register-table macros.
- `reg<NAME>` constants provide per-register offsets, for example `regBIF_BX0_PCIE_INDEX 0x000c`, `regBIF_BX0_BIF_DOORBELL_CNTL 0x00fd`, `regBIF_BX_DEV0_EPF0_VF0_MAILBOX_CONTROL 0x013e`, and `regRCC_DEV0_EPF0_VF15_GFXMSIX_PBA 0x0800`.
- `reg<NAME>_BASE_IDX` constants select the hardware base segment for the corresponding offset. In this line range the visible base-index distribution is `0`: 57 macros, `1`: 90 macros, `2`: 677 macros, and `3`: 289 macros.
- `cfgPSWUSCFG0_0_*` constants define PCIe configuration-space addresses starting at base address `0xfffe00000000`, such as vendor/device IDs, command/status, PCIe capability registers, MSI fields, VC, AER, secondary PCIe capability, ACS, multicast, and lane equalization fields.
- The chunk has 2,339 `#define` lines. Excluding the include guard macro, it exposes 1,113 `reg*` offset macros, 1,113 matching `reg*_BASE_IDX` macros, and 112 `cfg*` address macros.
- Some different names intentionally share offsets. Examples visible in this chunk include DPA substate allocations packed into the same endpoint offsets, `RCC_CONSOLE_IOV_FIRST_VF_OFFSET` and `RCC_CONSOLE_IOV_VF_STRIDE` sharing `0x008f`, and `cfgPSWUSCFG0_0_MSI_MSG_ADDR_HI` sharing `0xfffe000000a8` with `cfgPSWUSCFG0_0_MSI_MSG_DATA`.

## Control Flow

There is no runtime control flow in this chunk. Its effect is indirect through compile-time macro expansion.

Typical consumer flow is:

1. A source file includes `nbio_4_3_0_offset.h` and the matching `nbio_4_3_0_sh_mask.h`.
2. Register helper macros paste or reference a symbolic register name.
3. For `reg*` macros, helpers combine the offset with the matching `*_BASE_IDX` value and the ASIC base-address table.
4. For `cfg*` macros, consumers use the already expanded configuration-space address constant directly or through config-space access helpers.
5. MMIO/config-space read, write, or update helpers perform the actual hardware access.

Any control-flow consequence comes from consumers using these constants to program hardware. A wrong offset or base index can route later reads/writes to the wrong NBIO, PCIe, doorbell, interrupt, virtualization, MSI-X, or config-space register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware address state for NBIO/BIF/RCC/GDC and PCIe config blocks.
- State affected by consumers includes PCIe index/data windows, BIOS/SBIOS/driver/FW scratch registers, BIF/RCC interrupt controls, MMIO CAM remapping, doorbell aperture controls, HDP coherency flush/invalidate controls, transaction-pending status, BIF ring-buffer registers, GPU IOV configuration, host/peer bus-number and framebuffer-offset registers, endpoint link/LTR/DPA/PME controls, strap-derived configuration, VF mailbox registers, MSI-X vector tables/PBA, and PCIe standard/enhanced capability state.
- The per-VF blocks expose the same logical register shapes for VF0 through VF15. Consumers may iterate or select a VF-specific macro family at compile time rather than deriving a VF stride dynamically from this header.
- The `cfgPSWUSCFG0_0_*` constants encode byte-granular PCIe config-space addresses, unlike the earlier word-like `reg*` offsets. Mixing these two address styles would be a high-impact bug.

## Dependencies

- Direct includes found in this tree are `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`.
- Both SMU files include the matching field header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`, which supplies masks and shifts for many registers whose offsets are defined here.
- Runtime address construction depends on AMDGPU/SOC15 register helpers and the generated ASIC base-address tables. This header supplies offsets and base indexes, not the base-address table itself.
- Similar generated NBIF/NBIO headers, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`, contain related names and repeated layouts; those are useful for comparison but are not substitutes for this ASIC-specific contract.
- Field-level meaning and legal bit values are outside this offset chunk and must be resolved through the matching `*_sh_mask.h` file, PCIe specifications, or hardware register documentation.

## Risks And Invariants

- Exact generated-register-map fidelity is the primary invariant. A single numeric change can silently redirect low-level hardware accesses.
- Every visible `reg*` offset in this chunk has a visible matching `reg*_BASE_IDX`; consumers generally rely on this pairing. The `cfg*` constants intentionally do not have `*_BASE_IDX` pairs.
- The same numeric offset can be valid in multiple address blocks because the base index or block context differs. Duplicate-value checks must account for block-local decode and intentional aliases.
- VF0 through VF15 blocks are highly repetitive. Copy/paste or regeneration errors that change only a VF number, offset, base index, or macro prefix may compile but target the wrong virtual function.
- Base index `0`, `1`, `2`, and `3` are all present. Treating all NBIO offsets as one base segment would break SYSDEC, BIFDEC, PF/VF, and MSI-X register access.
- PCIe config-space constants in `cfgPSWUSCFG0_0_*` are byte addresses rooted at `0xfffe00000000`; they should not be fed into helpers expecting `reg*` offsets plus base indexes.
- The include guard opens in this chunk but closes much later in the file. This line range is not a standalone valid header by itself.
- Because this is generated code, local formatting and naming conventions are part of the API. Token-pasting users can break if prefixes, instance names, VF numbers, or `_BASE_IDX` suffixes change.

## Unresolved Cross-Chunk References

- The `nbio_pcie0_pswuscfg0_cfgdecp` block continues after line 2671 with `cfgPSWUSCFG0_0_PCIE_MC_RCV1`, multicast block registers, LTR/ARI/DLF/16GT capability registers, and later PCIe config fields.
- The rest of `nbio_4_3_0_offset.h` after this chunk contains additional NBIO/PCIe blocks and the closing `#endif` for `_nbio_4_3_0_OFFSET_HEADER`.
- The matching `nbio_4_3_0_sh_mask.h` file is outside this requested range, so bitfield semantics, reset values, and legal update masks cannot be verified from this chunk alone.
- Absolute `reg*` MMIO addresses cannot be resolved without the generated base-address tables and the SOC15/AMDGPU register-address helpers used by consumers.
- The authoritative generator or register database for this ASIC map is not present in the chunk, so the reasons for gaps, aliases, address-block ordering, and base-index choices remain external.


### chunk_ffafe8606dfb_0002 lines 2672-4991

# Chunk Research: chunk_ffafe8606dfb_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 2672-4991

## Scope

This chunk is a generated NBIO 4.3.0 register-offset header slice. It is data-only C preprocessor content: 2,192 `#define` constants and 32 visible `addressBlock` comments. It defines absolute configuration/register addresses for PCIe/NBIO blocks and contains no functions, structs, enums, inline helpers, or executable statements.

The range begins in the tail of the `cfgPSWUSCFG0_0` PCIe extended capability space, covering multicast, LTR, ARI, data-link feature, 16 GT/s PHY, lane equalization, lane margining, and 32 GT/s capability/status registers. It then covers the root-complex config space for device 0 RC0, physical endpoint function config spaces EPF0 through EPF3, BIF/RCC/NBIO control blocks at the `0x30200000` register aperture, shadow/SUM/SUC indirect-access windows, and virtual-function config spaces for EPF0 VF0 through the start of VF11.

The chunk ends mid-block at `cfgBIF_CFG_DEV0_EPF0_VF11_0_BASE_ADDR_6`; the remainder of VF11 and later VF blocks are outside this requested range.

## APIs And Data Defined

- The public API surface is a flat set of macro names beginning mostly with `cfg*`; each macro maps a symbolic NBIO/PCIe register name to an address literal.
- `cfgPSWUSCFG0_0_*` macros at `0xfffe00000304` through `0xfffe0000050c` expose PCIe switch/upstream config capability registers, including per-lane 16 GT/s equalization and margining fields.
- `cfgBIF_CFG_DEV0_RC0_*` macros define root-complex PCI config space at base `0xfffe10100000`, including standard PCI header fields, bridge window registers, power management, PCIe capability, slot control/status, MSI, SSID, vendor-specific capability, VC, AER, ACS, DLF, 16 GT/s lane/equalization/margining, and 32 GT/s link registers.
- `cfgBIF_CFG_DEV0_EPF0_0_*` through `cfgBIF_CFG_DEV0_EPF3_0_*` define physical endpoint-function config spaces at `0xfffe10200000`, `0xfffe10201000`, `0xfffe10202000`, and `0xfffe10203000`. These expose standard endpoint header/BAR/MSI/MSI-X registers plus PCIe capabilities such as AER, BAR enhanced capability, power budget, dynamic power allocation, ACS, PASID, SR-IOV on EPF0/EPF1, multicast on EPF0/EPF1, ARI, VF resizable BARs, and high-speed link capability where present.
- `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through `cfgBIF_CFG_DEV0_EPF0_VF10_0_*` define repeated virtual-function config spaces at `0xfffe10300000` plus `0x1000` per VF. Each complete VF block in this chunk has the standard endpoint header, BARs, PCIe capability, MSI/MSI-X, vendor-specific capability, AER, TLP prefix logs, and ARI registers.
- The visible `cfgBIF_CFG_DEV0_EPF0_VF11_0_*` block starts at `0xfffe1030b000` but is incomplete in this chunk, covering only standard header fields through BAR6.
- BIF/NBIO system and control macros include indexed config access windows (`cfgPCIE_INDEX`, `cfgPCIE_DATA`, `cfgPCIE_INDEX2`, high index registers), BIOS/SBIOS/driver/firmware scratch registers, MMIO register CAM/remap controls, interrupt controls, reset controls, doorbell controls, HDP flush/coherency controls, GPU address LUTs, ring-buffer registers, mailbox registers, BACO controls, pad controls, and GPUIOV/VF transaction-pending registers.
- RCC blocks define downstream/endpoint PCIe control/status/strap registers, DPA substate power allocation bytes, bus/config aperture registers, peer register ranges, captured host bus numbers, requester ID restore, LTR switch control, MSI-X vector table registers for EPF0 graphics vectors 0-3, and RCC strap registers for device/endpoint functions.
- Shadow/SUM/SUC macros define alternate/indirect config windows: `cfgSUM_INDEX`, `cfgSUM_DATA`, `cfgSUM_INDEX_HI`, `cfgSHADOW_*`, `cfgSUC_INDEX`, and `cfgSUC_DATA`.

## Control Flow

There is no runtime control flow in this chunk. The macros are consumed by C code at compile time when NBIO, PCIe, SR-IOV, reset, interrupt, doorbell, BACO, and register-access helpers need hardware addresses.

The implied consuming flow is:

1. A driver source file includes `nbio_4_3_0_offset.h` and the matching field mask/shift header.
2. Driver code references a macro directly, or token-pasting register-table macros construct a `cfg*` symbol.
3. Register access helpers use the numeric literal as an MMIO/config-space address or as an index/data target.
4. The hardware read/write affects PCIe config space, NBIO/BIF control state, RCC routing, doorbell/HDP flush state, interrupt delivery, SR-IOV VF layout, or power/link management.

Because this chunk is a generated address map, it influences runtime behavior only indirectly. A wrong literal or wrong symbolic name can send a later MMIO/config access to the wrong register while leaving C control flow unchanged.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Constants in the `0xfffe10...` range represent config-space state for RC0, EPF0-EPF3, and EPF0 VFs. Consumers can read identity/header/capability state, program command/BAR/MSI/MSI-X/control registers, and inspect AER/link/status registers through these addresses.
- Constants in the `0x3020...` and `0x3024...` ranges represent NBIO/BIF/RCC MMIO state. Consumers can affect reset sequencing, interrupts, link/power controls, BACO entry/exit timing, doorbell apertures, HDP coherency flush/invalidate operations, address LUTs, GPUIOV routing, mailbox communication, and MSI-X vector programming.
- The shadow and indirect-access registers provide stateful windows: writes to index registers such as `cfgPCIE_INDEX`, `cfgPCIE_INDEX_HI`, `cfgSUM_INDEX`, or `cfgSUC_INDEX` select a target, while paired data registers access the selected target. Consumers must preserve ordering around those accesses.
- Repeated VF blocks encode a `0x1000` stride from VF0 through VF11. SR-IOV setup code is likely to depend on this regular layout when mapping or validating virtual functions.
- Some duplicate addresses are intentional PCI layout aliases, not separate storage. Examples include MSI 32-bit/64-bit layout overlays such as `*_MSI_MSG_ADDR_HI` sharing an address with `*_MSI_MSG_DATA`, `*_MSI_MASK` sharing with `*_MSI_MSG_DATA_64`, and `*_MSI_MASK_64` sharing with `*_MSI_PENDING`.

## Dependencies

- The primary consumers are AMDGPU NBIO 4.3.0, PCIe, BIF, RCC, SR-IOV, interrupt, doorbell, HDP, BACO, and reset code that includes this generated offset header.
- The matching field-definition dependency is the NBIO 4.3.0 mask/shift header in the same generated register family, typically used to interpret or update bitfields for the offsets defined here.
- Register access depends on AMDGPU MMIO/config helpers capable of using absolute `cfg*` addresses and indexed windows such as PCIE/SUM/SUC index/data pairs.
- PCI/PCIe semantics are an external dependency: many offsets correspond to standard PCI config header fields and PCIe capabilities, while AMD-specific capability/register meanings require the generated mask header or hardware database.
- Cross-file register-table code may assume exact macro spelling. The `cfgBIF_CFG_DEV0_EPF<N>_0_*`, `cfgBIF_CFG_DEV0_EPF0_VF<N>_0_*`, `cfgRCC_*`, and `cfgBIF_BX_PF_*` naming schemes are part of the compile-time interface.
- Neighbor chunks in this same header define the opening include guard, earlier NBIO blocks, and later VF/config blocks; this chunk is not a standalone complete header.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. Any changed address literal can silently redirect hardware access to a different config register or NBIO control register.
- Macro names are API surface. Renaming an EPF/VF instance, changing suffix order, or normalizing names can break token-pasting users even when numeric addresses stay correct.
- Duplicate address values must be interpreted with PCI register layout context. MSI and MSI-X aliases in this chunk are expected overlays and should not be mechanically deduplicated.
- Repeated EPF and VF blocks look highly regular but are not identical. EPF0 and EPF1 include broader SR-IOV/multicast/VF-resize coverage than EPF2 and EPF3, and VF blocks are smaller than PF blocks. Copying one block's capability set across another would be risky.
- The complete VF blocks follow a visible `0x1000` stride, but this chunk ends in the middle of VF11. Chunk-local completeness checks will report missing VF11 capability/MSI/AER/ARI registers unless they account for the next chunk.
- Indirect windows such as PCIE/SUM/SUC index/data registers require ordered access by consumers. A report or refactor that treats index and data macros as independent plain registers can miss ordering and locking requirements.
- BIF/RCC control registers affect reset, interrupts, doorbells, HDP flushes, mailbox communication, BACO, address translation, and GPUIOV state. Incorrect accesses can have broader system effects than ordinary status reads.
- Many addresses are byte-granular PCI config offsets rather than uniformly 32-bit aligned MMIO registers, for example capability bytes and per-lane/per-substate byte fields. Consumers must use access widths appropriate to each field.

## Unresolved Cross-Chunk References

- Lines before 2672 contain the start of the `cfgPSWUSCFG0_0` block and the file's include guard/license context.
- Lines after 4991 contain the remainder of `cfgBIF_CFG_DEV0_EPF0_VF11_0_*`, later VF config-space blocks, additional NBIO register groups, and the closing include guard.
- Field-level semantics for every register are unresolved in this chunk because masks/shifts and generated hardware descriptions are outside the requested range.
- The actual driver paths that use each macro are outside this chunk; this report can infer likely consumers from names but cannot prove all call sites from this slice alone.
- Absolute address interpretation for indirect/indexed windows depends on access helpers and hardware aperture setup outside the chunk.


### chunk_ff284c0f3867_0003 lines 4992-7551

# Chunk Research: chunk_ff284c0f3867_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 4992-7551

## Scope and Role

This chunk is a generated AMD NBIO 4.3.0 register offset header segment. It contains preprocessor `#define` constants only: there are no functions, structs, enums, local variables, executable statements, or include directives in the requested range.

The visible API is a set of global register-address and register-index macros for NBIO/NBIF, PCIe, BIF, RCC, endpoint-function, root-complex, and SR-IOV virtual-function configuration spaces. The range contains 2,264 `#define` lines: 1,156 `cfg...` absolute configuration-space addresses and 1,108 `reg...` register-index macros plus their `_BASE_IDX` companions. The chunk starts in the middle of the `cfgBIF_CFG_DEV0_EPF0_VF11_0_*` PCI configuration-space block and ends in the middle of the `regBIF_CFG_DEV0_EPF0_VF0_*` block.

## Visible APIs and Register Surface

- Lines 4992-5053 complete the tail of `cfgBIF_CFG_DEV0_EPF0_VF11_0_*` after the standard PCI header BAR fields. Visible VF11 addresses cover CardBus CIS pointer, adapter/ROM/capability/interrupt fields, PCIe capability, device/link capability/control/status pairs, MSI/MSI-X registers, vendor-specific extended capability, advanced error reporting, TLP prefix logs, and ARI capability/control.
- Lines 5054-5381 define complete absolute config-address blocks for `cfgBIF_CFG_DEV0_EPF0_VF12_0_*`, `VF13`, `VF14`, and `VF15`, each with base addresses `0xfffe1030c000` through `0xfffe1030f000`. These four blocks expose the same VF PCI configuration layout as VF11: vendor/device IDs, command/status, class code bytes, six BARs, interrupt bytes, PCIe caps, MSI/MSI-X, vendor-specific extended caps, AER/header/TLP logs, and ARI.
- Lines 5382-6421 define repeated per-VF BIF/RCC absolute-address blocks for VF0 through VF15. Each VF uses a `0xd0000000 + VF * 0x80000` base pattern and supplies:
  - `cfgBIF_BX_DEV0_EPF0_VF*_BIFPFVFDEC1` addresses for BME status, atomic error log, doorbell self-ring GPA aperture controls, HDP coherency flush/invalidate controls, GPU HDP flush request/done, BIF transaction pending, GFX address LUT bypass, mailbox transmit/receive dwords, mailbox control/interrupt control, and VM/HV mailbox.
  - `cfgBIF_BX_DEV0_EPF0_VF*_SYSPFVFDEC` indirect MM index/data/index-high addresses.
  - `cfgRCC_DEV0_EPF0_VF*_BIFPFVFDEC1` RCC error log, doorbell aperture enable, config memory size/reserved, and IOV function identifier addresses.
  - `cfgRCC_DEV0_EPF0_VF*_BIFDEC2` GFX MSI-X vector table addresses for vectors 0-3 plus the MSI-X PBA.
- Lines 6422-6587 define `regPCIEP_*`, `regPSWUSP0_*`, and related register indices for the `nbio_pcie0_pswusp0_pciedir_p` port block. These include PCIe port reserved/scratch/control, requester ID, lane status, RX control and expected sequence number, physical/transaction error injection, NAK counter, link-control/training/width/speed/state registers, straps, L1 PM substates, BCH ECC, equalization coefficient controls, TX sequence/replay/ack-latency controls, TX credit advertisement/init/status, and flow-control registers for posted, non-posted, completion, and VC1 traffic.
- Lines 6588-6897 define the `nbio_pcie0_pciedir` `regPCIE_*` block. It covers PCIe controller and bus controls, RX NAK counters, AER mask, LC state/status registers, write-protect control, last received/transmitted TLP logs, I2C register access, SDP attributes, performance counter controls and counts across TXCLK1-TXCLK10, strap registers, PRBS control/status/bit/error counters for lanes 0-15, software reset command/control registers, CPM controls, SMN aperture IDs, lane counter control, SMU interrupt-pin sharing indicators, PCIe programming master/slave controls, RX margining settings, TX tracking, HIP registers, and SMU fenced registers.
- Lines 6898-6923 define `regPSWUSCFG0_*` bridge/secondary bus configuration indices plus `regPCIE_LC_RXRECOVER_RXSTANDBY_CNTL`.
- Lines 6924-6959 define `regBIF_CFG_DEV0_RC_*` root-complex config-space indices for secondary/subordinate bus, IO/memory/prefetchable windows, slot capability/control/status, and SSID capability.
- Lines 6960-7487 define a large `regBIF_CFG_DEV0_EPF0_*` endpoint-function config-space block. It includes standard PCI header fields, vendor/PMI/PCIe capability headers, device/link caps and control/status, MSI/MSI-X, vendor-specific capabilities, virtual-channel capability/resource registers, device serial number, AER logs, resizable BAR and VF resizable BAR capabilities, power budget, DPA, secondary PCIe capability, per-lane equalization and lane error status, SR-IOV capability/control/status/VF BARs/VF stride/device ID, data-link feature and 16 GT PHY capability registers, PCIe margining lane controls/status, and 32 GT link capability/control/status.
- Lines 7488-7551 begin `regBIF_CFG_DEV0_EPF0_VF0_*`, the indexed VF0 config-space equivalent. The visible portion covers IDs, command/status, class code/header bytes, six BARs, CIS/adapter/ROM/cap pointer, interrupt bytes, PCIe capability header, device capability, and the first device control/status register index.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order, grouped by `// addressBlock` and `// base address` comments.

The implicit use flow is compile-time constant selection. Driver code includes this header, chooses a `cfg...` absolute address or `reg...` register index macro, and passes that constant to AMDGPU/NBIO register access helpers. For `reg...` macros, the adjacent `_BASE_IDX` macro selects the register base aperture used by the helper layer; all visible `_BASE_IDX` values in this range are `5`.

## State and Data Model

- The chunk models hardware register locations, not software-owned mutable state.
- `cfg...` values are absolute configuration-space addresses. The VF PCI config blocks use byte-granular offsets for 8-bit and 16-bit PCI config fields, while some overlapping PCI encodings intentionally share addresses, such as `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` in the MSI layout.
- `reg...` values are register indices rather than the full comments' base addresses. They are paired with `_BASE_IDX` constants, making the actual access path dependent on external register-helper logic and base-index tables.
- Many names encode PCIe architectural concepts: standard config headers, PCIe capability structures, MSI/MSI-X, AER, ARI, SR-IOV, virtual channels, resizable BARs, lane equalization, 16 GT/32 GT link features, margining, flow-control credits, PRBS diagnostics, and software reset controls.
- VF repetition is a major invariant. VF0-VF15 BIF/RCC absolute blocks repeat the same register set at `0x80000` address spacing; VF12-VF15 config-space blocks repeat the same `0x1000` spacing pattern used by adjacent VF config blocks.
- The endpoint-function indexed register block maps multiple PCI config fields onto shared dword indices. Consumers must combine these offsets with matching shift/mask headers or helper macros to access sub-dword fields correctly.

## Dependencies

- This file's include guard, license, and earlier/later address blocks are outside or partly outside the requested line range.
- Consumers depend on AMDGPU register access helpers that understand NBIO base indices, indirect MM index/data pairs, and the distinction between `cfg...` absolute addresses and `reg...` indexed addresses.
- Bitfield definitions are not present here. Correct sub-field packing/extraction requires matching generated shift/mask headers for NBIO 4.3.0 or PCI config helpers that know field widths and positions.
- Runtime code that programs PCIe link training, power management, SR-IOV, MSI/MSI-X, HDP coherency flushing, doorbell apertures, mailbox traffic, software reset, PRBS, or margining is elsewhere in the AMDGPU driver.
- The source of truth for address validity and access semantics is the AMD hardware register database or generated register spec. This chunk does not encode access width, read/write permissions, reset values, side effects, or polling requirements.

## Risks and Invariants

- Boundary risk: line 4992 starts after the `VF11` block header and after the beginning of the VF11 config-space fields. A local-only parser sees the tail of VF11 without `VENDOR_ID`, `DEVICE_ID`, command/status, class, and BAR definitions that appear before this chunk.
- Boundary risk: line 7551 ends before the rest of `regBIF_CFG_DEV0_EPF0_VF0_*`, so VF0 link, MSI/MSI-X, AER, ARI, and other config-space indices continue in the following chunk.
- Macro namespaces are global. Including an incompatible ASIC generation or mixing `cfg...` and `reg...` constants in the wrong helper path can silently target the wrong hardware address.
- Several PCI fields intentionally alias the same byte or dword address because they are subfields of the same PCI config register or alternate 32-bit/64-bit capability layouts. Scripts must not treat duplicate numeric values as duplicate macro bugs without checking the PCI structure.
- The repeated VF blocks are highly regular, so a generator or copy error can be hard to detect by inspection. Invariants visible here include fixed VF spacing and identical register suffix sets across VF0-VF15 BIF/RCC blocks.
- `_BASE_IDX` is part of the register API. Dropping it when porting these constants to another access layer can route reads/writes through the wrong register aperture.
- Names such as reset, error injection, HDP flush, mailbox, AER status, PRBS clear/status, and MSI-X vector control imply side effects in hardware, but this header gives no sequencing or access-mode constraints. Callers must rely on consumer code and hardware documentation.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the `VF11` address-block comment and the first part of `cfgBIF_CFG_DEV0_EPF0_VF11_0_*`.
- The next chunk is needed to complete `regBIF_CFG_DEV0_EPF0_VF0_*` after `DEVICE_STATUS`, including the remaining VF0 PCIe capability and extended capability indices.
- Earlier chunks contain file-level guard context and earlier NBIO address blocks that may define base-index conventions used by this range.
- Later chunks likely continue indexed VF config blocks for additional VFs, needed to verify that the `regBIF_CFG_DEV0_EPF0_VF*_*` pattern matches the absolute `cfg...` VF blocks.
- Matching shift/mask headers and AMDGPU call sites are outside this chunk; they are required to resolve bit-level semantics, register access widths, read/write side effects, and runtime sequencing.


### chunk_f0fe7dbb3685_0004 lines 7552-10004

# Chunk Research: chunk_f0fe7dbb3685_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 7552-10004

## Scope

This chunk is a generated-style NBIO 4.3.0 register offset header slice. It contains C preprocessor constants only: no functions, structs, enums, storage, conditionals, or executable statements are defined in the requested range.

The visible content is the PCIe/BIF configuration-space register map for SR-IOV virtual functions on `DEV0_EPF0`. The range starts in the middle of `VF0`, contains complete `VF1` through `VF14` blocks, and ends in the middle of `VF15`.

The chunk contains 2,393 `#define` lines: 1,197 register-offset macros and 1,196 `_BASE_IDX` macros. The one-extra register macro comes from the end boundary: `regBIF_CFG_DEV0_EPF0_VF15_PCIE_VENDOR_SPECIFIC_HDR` appears at line 10004, while its `_BASE_IDX` pair is just outside the chunk at line 10005.

## APIs And Data Defined

The public API surface is a macro namespace consumed by AMDGPU register helpers:

- `regBIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>` defines a DWORD-style NBIO register offset for virtual function `N`.
- `regBIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>_BASE_IDX` defines the SOC15 register-base table index. Every visible base index value in this chunk is `5`.
- Address-block comments identify per-VF blocks such as `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp` with absolute hardware base addresses like `0x10161000`.

Visible virtual-function coverage:

- Tail of `VF0`: starts at PCIe link capability/control/status registers and continues through PCIe capability 2, MSI, MSI-X, vendor-specific PCIe capability, Advanced Error Reporting, TLP prefix logs, and ARI capability/control.
- Complete `VF1` through `VF14`: each block exposes the same PCI configuration header, PCIe capability, MSI/MSI-X, vendor-specific, AER, TLP prefix, and ARI register families.
- Start and middle of `VF15`: covers the PCI configuration header through MSI/MSI-X and ends at `PCIE_VENDOR_SPECIFIC_HDR`; the rest of `VF15` is outside the chunk.

The complete VF blocks use a regular offset pattern. For example, `VF1` begins at `0x18400`, `VF2` at `0x18800`, and subsequent full blocks advance by `0x400`; their address-block comments likewise advance by `0x1000` from `0x10161000` through `0x1016e000`. Register names inside each full block include:

- PCI config identity/control fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class fields, cache/latency/header/BIST, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, CIS pointer, subsystem adapter ID, ROM base, capability pointer, and interrupt line/pin/min/max latency.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus the corresponding capability/control/status 2 and link 2 registers.
- MSI/MSI-X fields: MSI capability/control, message address/data, 64-bit data/mask/pending variants, MSI-X capability/control, table, and PBA.
- Extended PCIe capability fields: vendor-specific capability header/registers, AER status/mask/severity/capability/header-log registers, TLP prefix log registers, and ARI capability/control.

Several symbolic names intentionally share the same offset because they name subfields in the same PCI config DWORD. Examples include `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, multiple class-code bytes at the same offset, `DEVICE_CNTL` and `DEVICE_STATUS`, and `LINK_CNTL` and `LINK_STATUS`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Continue an already-open `VF0` block from `LINK_CAP`.
2. Define complete blocks for `VF1` through `VF14` in ascending virtual-function order.
3. Start `VF15` and stop at `PCIE_VENDOR_SPECIFIC_HDR`.

Runtime control flow is in consumers that include this header and issue register accesses through helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, or related SOC15 offset macros. Those helpers combine the register macro with `reg##_BASE_IDX` and the device register-base table.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver objects, take locks, or branch.

The constants indirectly define the addresses used to inspect or program virtual-function PCIe state. Incorrect values could affect VF PCI identity/configuration, BAR decode, interrupt programming, PCIe link reporting/control, MSI/MSI-X setup, AER reporting, TLP-prefix diagnostics, ARI behavior, or vendor-specific PCIe capability handling.

Because these are offset macros only, they must stay synchronized with the matching field definitions in `nbio_4_3_0_sh_mask.h` and with the SOC15 NBIO base-address table. A correct field mask paired with the wrong offset, or a correct offset paired with the wrong base index, can target the wrong NBIO register.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c` includes `nbio/nbio_4_3_0_offset.h` and `nbio/nbio_4_3_0_sh_mask.h` for NBIO 4.3 register programming.
- `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c` and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c` include this offset header for SMU 13 power-management paths that need NBIO registers.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h` defines `SOC15_REG_OFFSET(ip, inst, reg)` as a token-pasting consumer of `reg##_BASE_IDX`; this is the key dependency that makes each `_BASE_IDX` macro part of the compile-time API.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` provides direct and PCIe register helpers such as `RREG32`, `WREG32`, `RREG32_PCIE`, and `WREG32_PCIE`; higher-level code can use the offsets from this header through those access layers.
- The authoritative source for the numeric offsets is external/generated ASIC register metadata. This file does not itself validate silicon correctness or register access permissions.

## Risks And Invariants

- The main invariant is exact register/base-index pairing. Every full visible register macro should have a matching `_BASE_IDX` macro with value `5`; line 10004 is a boundary exception whose base-index pair is outside the chunk.
- The repeated VF layout is a generated-header invariant. A copy/generation error can compile cleanly while pointing one virtual function at another VF's config-space region.
- Offsets are DWORD-style MMIO offsets, not byte offsets. The analogous `nbif_6_3_1_offset.h` configuration-space macros use byte-looking `cfg...` offsets, so mixing `reg...` and `cfg...` naming conventions would be a consumer-side bug.
- Shared offsets are expected for low/high halves or multiple fields in one PCI config DWORD. Deduplicating or "fixing" these aliases would break symbolic access patterns for individual fields.
- PCIe status/error macros in this chunk name hardware status, mask, severity, and log registers. Consumer code must respect hardware read/write semantics; this offset header does not distinguish read-only, write-one-to-clear, sticky, or side-effecting fields.
- MSI/MSI-X address/data/mask/pending registers and BAR registers are security-sensitive in SR-IOV paths. Wrong offsets could misroute interrupts, corrupt VF address decode, or expose/alter another function's configuration state.
- `VF15` is incomplete in this chunk. Any local analysis that assumes complete coverage of `VF15` would miss the remaining vendor-specific, AER, TLP prefix, and ARI macros.

## Unresolved Cross-Chunk References

- The beginning of `VF0` is before this range, including its address-block comment, base address, PCI config header, BARs, interrupt line/pin/min/max latency, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, and `DEVICE_STATUS`.
- The `VF15_PCIE_VENDOR_SPECIFIC_HDR_BASE_IDX` macro and the rest of `VF15` follow this range, including vendor-specific registers, AER registers, TLP prefix logs, and ARI capability/control.
- Earlier non-VF, PF, RCC, doorbell, strap, and NBIO blocks in this same offset header are outside the chunk.
- Later blocks after `VF15` and the file-level closing include-guard context are outside this chunk.
- Matching shifts/masks in `nbio_4_3_0_sh_mask.h`, SOC15 IP base setup, and all actual read/write sequencing live outside this macro-only slice.


### chunk_6cbffd6ee911_0005 lines 10005-12435

# Chunk Research: chunk_6cbffd6ee911_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 10005-12435

## Scope

This chunk is a generated AMD NBIO 4.3.0 register-offset header slice. It contains only preprocessor `#define` constants for register offsets and matching `_BASE_IDX` constants; it defines no functions, structs, or executable code.

The range starts at the tail of the previous `BIF_CFG_DEV0_EPF0_VF15` PCIe capability block, then covers complete endpoint-function config-space blocks for `DEV0_EPF1`, `DEV0_EPF2`, and `DEV0_EPF3`, several RCC port decoder register blocks at base `0x10131000`, and the beginning of a PCIe MSI-X vector table at base `0x10170000`. The range ends mid-entry in `regPCIEMSIX_VECT173_*`.

## APIs And Data Defined

- The exported API surface is a set of C preprocessor symbols consumed by AMDGPU register access code and generated field-mask headers.
- Every visible register offset has a companion `_BASE_IDX` macro set to `5`, indicating that consumers should use register-base index 5 for address calculation.
- The chunk contains 2,400 `#define` lines: 1,200 offset macros and 1,200 `_BASE_IDX` macros.
- The visible offset macro groups are:
  - `regBIF_CFG_DEV0_EPF0_VF15_*` tail entries: 20 offsets for vendor-specific, AER, TLP prefix log, and ARI capability registers.
  - `regBIF_CFG_DEV0_EPF1_*`: 187 offsets from `VENDOR_ID` at `0x10400` through `PCIE_VF_RESIZE_BAR6_CNTL` at `0x1053c`.
  - `regBIF_CFG_DEV0_EPF2_*`: 122 offsets from `VENDOR_ID` at `0x10800` through `PCIE_ARI_CNTL` at `0x108cb`.
  - `regBIF_CFG_DEV0_EPF3_*`: 122 offsets from `VENDOR_ID` at `0x10c00` through `PCIE_ARI_CNTL` at `0x10ccb`.
  - `regRCC_DEV0_1_*`, `regRCC_EP_DEV0_1_*`, `regRCC_DWN_DEV0_1_*`, and `regRCC_DWNP_DEV0_1_*`: 54 RCC and endpoint/downstream decoder offsets, mostly in the `0xc440..0xc47a` range.
  - `regPCIEMSIX_VECT*_*`: MSI-X table offsets for complete vectors 0 through 172, plus the first three offset macros of vector 173.

## Register Blocks

- `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, base address `0x10141000`, starts at line 10048. It models a PCI endpoint function config space: standard PCI header fields, BARs, power-management capability, PCIe capability, MSI/MSI-X, vendor-specific capability, AER, BAR enhanced capability, power budget, DPA, secondary PCIe capability, lane equalization controls, ACS, PASID, multicast, LTR, ARI, SR-IOV, and VF resize BAR capabilities.
- `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, base address `0x10142000`, starts at line 10426. It mirrors the same basic PCI/PCIe/MSI/MSI-X/AER/BAR/DPA/ACS/PASID/ARI pattern, but the visible generated block is smaller than EPF1 and ends at ARI.
- `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, base address `0x10143000`, starts at line 10674. It follows the EPF2 pattern and ends at ARI.
- `nbio_nbif0_rcc_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_dwn_dev0_RCCPORTDEC`, and `nbio_nbif0_rcc_dwnp_dev0_RCCPORTDEC` all use base address `0x10131000`. They expose root/endpoint/downstream PCIe control, strap, requester ID, LTR, DPA, error, RX/TX, link-speed, and margining-related registers.
- The MSI-X table has only a base-address comment, `0x10170000`, in this chunk. Each complete vector uses four consecutive dword-style offsets: `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`.

## Control Flow

There is no runtime control flow in this source range. Control flow appears only in consumers that include this header and select a macro for MMIO/config-space reads or writes.

The implicit access flow is data-driven:

1. Driver code selects a symbolic register macro, for example an EPF config register, RCC control register, or MSI-X vector field.
2. Register access helpers combine the offset macro with the corresponding `_BASE_IDX` value.
3. Companion field-mask/shift definitions outside this offset header are normally used to isolate or update bitfields inside the selected register.

## State And Data Effects

- The chunk itself has no storage and mutates no state.
- These macros name hardware state locations. Reads and writes through consumers can affect PCIe endpoint configuration, SR-IOV state, interrupt message routing, AER reporting, link control, DPA/power management, and RCC port behavior.
- Several symbols intentionally alias the same offset because they name different bitfields within one PCI config dword. Examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, MSI 32-bit/64-bit variants, and capability `CAP`/`CNTL` fields.
- MSI-X vector entries are positional state. Vector `N` is laid out as four consecutive offsets starting at `0x1c000 + 4*N`; incorrect vector arithmetic would target the wrong interrupt address, data, or mask/control field.

## Dependencies

- This file is an offset companion to AMDGPU ASIC register headers. It is useful only when included by driver code that knows the NBIO 4.3.0 register-base table and the access helpers used for base index 5.
- Field-level semantics are not in this chunk. They are expected to come from sibling generated headers, commonly named with `_sh_mask.h` patterns, or from PCI/PCIe architectural definitions.
- The endpoint config-space blocks depend on PCI/PCIe conventions for standard header registers, capability list layout, AER, MSI, MSI-X, ACS, PASID, ARI, SR-IOV, and resize BAR capabilities.
- The RCC blocks depend on NBIO/RCC-specific hardware behavior not described by the macro names alone.

## Risks And Invariants

- Chunk boundaries are not semantic boundaries. Line 10005 is a `_BASE_IDX` macro for a `BIF_CFG_DEV0_EPF0_VF15` register whose offset macro appears before this range, and line 12435 is `regPCIEMSIX_VECT173_MSG_DATA` without its `_BASE_IDX` or `CONTROL` companion in this chunk.
- The `_BASE_IDX` value is uniformly `5`; changing it for any symbol would redirect accesses to a different register aperture.
- Duplicate offsets are expected for split fields. Deduplicating them mechanically would remove meaningful symbolic names used by callers.
- The EPF1/EPF2/EPF3 blocks are patterned but not identical. Copying EPF1 assumptions to EPF2 or EPF3 would overstate capabilities that are not present in their generated blocks.
- MSI-X vector offsets must remain contiguous and correctly numbered. The table is large and repetitive, so off-by-one generation or manual editing errors could silently reroute interrupts.
- Since this appears generated, manual edits should be treated as high risk unless the generator, register database, and downstream field-mask headers are updated together.

## Unresolved Cross-Chunk References

- The start of the `BIF_CFG_DEV0_EPF0_VF15` block and the offset macro paired with line 10005 are before this chunk.
- The remainder of the MSI-X table, beginning with the `_BASE_IDX` for `regPCIEMSIX_VECT173_MSG_DATA` and the `regPCIEMSIX_VECT173_CONTROL` entry, continues after this chunk.
- Consumers that read/write these macros are outside this chunk; no direct call sites are visible here.
- Bitfield masks, shifts, reset values, access permissions, and side-effect semantics are outside this offset-only header range.
- The generator or source register database that produced these constants is not visible in this chunk.


### chunk_3e1ec2f6dfbf_0006 lines 12436-14910

# Chunk Research: chunk_3e1ec2f6dfbf_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 12436-14910

## Scope and Role

This chunk is a generated AMD NBIO 4.3.0 register offset header segment. It contains preprocessor constants only: no functions, structs, enums, runtime branches, or executable statements. The exported API is a set of register-name macros and matching base-index macros used by AMDGPU NBIO/PCIe/GDC code to address hardware registers.

Within the requested range there are 2,396 visible `#define` entries: 1,198 register offset macros and 1,198 matching `_BASE_IDX` macros. The range starts in the middle of the PCIe MSI-X vector table with `regPCIEMSIX_VECT173_MSG_DATA_BASE_IDX`, then continues through vectors 173-255, PCIe MSI-X pending-bit-array entries, RCC/BIF register groups, and GDC/SION register groups. It ends inside the start of the `nbio_nbif0_gdc_GDCDEC` block at `regGDC1_NGDC_RESERVED_0`, before that register's `_BASE_IDX` and later GDC/RAS offsets.

## APIs and Macro Families

The visible API convention is:

- `reg<NAME>`: numeric register offset value for an NBIO 4.3.0 hardware register.
- `reg<NAME>_BASE_IDX`: generated base-index selector used with the AMD register-access infrastructure to choose the correct register base/aperture.

Major visible groups:

- Lines 12436-13094: tail of the PCIe MSI-X table under the earlier `0x10170000` base-address marker. The chunk includes the tail of vector 173 and all vectors 174-255. Each vector repeats `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`; all use base index 5 and monotonically advance from `0x1c2b7` through `0x1c3ff`.
- Lines 13097-13113: PCIe MSI-X PBA registers `regPCIEMSIX_PBA_0` through `regPCIEMSIX_PBA_7`, offsets `0x1c400` through `0x1c407`, also base index 5.
- Lines 13116-13141: `nbio_nbif0_rcc_shadow_reg_shadowdec`, base address `0x10130000`, defining PCI configuration shadow/SUC index-data offsets such as `regSHADOW_COMMAND`, base-address and bridge-window fields, and `regSUC_INDEX`/`regSUC_DATA`.
- Lines 13144-13151: `nbio_nbif0_bif_swus_SUMDEC`, base address `0x1013b000`, defining `regSUM_INDEX`, `regSUM_DATA`, and `regSUM_INDEX_HI`.
- Lines 13154-13587: `nbio_nbif0_rcc_strap_rcc_strap_internal`, base address `0x10100000`, defining a large `RCC_STRAP1_*` family for BIF strap registers, DEV0 port straps, and DEV0/DEV1/DEV2 EPF strap registers.
- Lines 13590-13653: `nbio_nbif0_bif_rst_bif_rst_regblk`, base address `0x10100000`, defining reset and reset-interrupt offsets: hard/self resets, VPU reset, PF FLR reset controls for PF0-PF3, D3hot-to-D0 reset controls, interrupt status/mask registers, and D-state value registers.
- Lines 13656-13840: `nbio_nbif0_bif_misc_bif_misc_regblk`, base address `0x10100000`, defining miscellaneous BIF/NBIF controls: ROM offset, BIOS strap control, scratch, interrupt line polarity/enable, VC allocation, BIFC DMA attributes, BME/error logs, timeout, broadcast, early-wakeup, and performance counter high-half offsets.
- Lines 13842-13843: `nbio_nbif0_bif_misc_pfvf_bif_misc_pfvf_regblk` is present as an empty address-block marker within this range.
- Lines 13846-13870: `nbio_nbif0_bif_ras_bif_ras_regblk`, base address `0x10100000`, defining BIFL RAS central control/status, leaf controls/statuses, IOHUB RAS interrupt control, and IOHUB virtual-wire response.
- Lines 13874-14075: RCC downstream/downstream-port/endpoint/device blocks at base address `0x10120000`, including `RCC_DWN_DEV0_2_*`, `RCC_DWNP_DEV0_2_*`, `RCC_EP_DEV0_*`, and `RCC_DEV0_*` registers for PCIe control, link/speed/LTR, DPA power allocation, PME, error control, GPUIOV/HostVM, peer regions, bus numbering, XDMA, and requester ID restoration.
- Lines 14078-14416: `nbio_nbif0_bif_bx_SYSDEC`, base address `0x10120000`, defining `BIF_BX1_*` offsets for indirect PCIE index/data access, SBIOS/BIOS/driver/firmware scratch registers, RLC/VCE/UVD interrupt controls, GFX MMIO remap CAM entries, temperature, D3F4, MSI-X vector validation, latency/reset/power controls, and save/restore/S5 memory-power registers.
- Lines 14268-14275: `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, defining PF1 indirect PCIE index/data registers.
- Lines 14278-14415: `nbio_nbif0_bif_bx_BIFDEC1`, continuing `BIF_BX1_*` functional offsets for BIF/doorbell/HDP/translation/mailbox and PCIE controls.
- Lines 14418-14467: `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`, defining PF1 BME/atomic-error, doorbell aperture, HDP coherency flush/invalidate, GPU HDP flush status, transaction-pending, address-LUT bypass, mailbox transfer/receive buffers, mailbox interrupt/control, and VMHV mailbox offsets.
- Lines 14470-14571: `nbio_nbif0_rcc_strap_BIFDEC1:1`, base address `0x10120000`, defining `RCC_STRAP2_*` BIF, DEV0 port, and DEV0 EPF0/EPF1 strap offsets.
- Lines 14574-14739: `nbio_nbif0_gdc_dma_sion_SIONDEC`, base address `0x1400000`, defining `GDC_DMA_SION_*` scheduling/credit registers for client lanes CL0-CL3 and common control registers. All use base index 3.
- Lines 14742-14901: `nbio_nbif0_gdc_hst_sion_SIONDEC`, base address `0x1400000`, defining `GDC_HST_SION_*` scheduling/credit registers for CL0-CL2, `GDC_HST_SION_CNTL_REG0/1`, and `S2A_DOORBELL_ENTRY_0_CTRL` through `S2A_DOORBELL_ENTRY_15_CTRL` plus `S2A_DOORBELL_COMMON_CTRL_REG`. All use base index 3.
- Lines 14904-14910: start of `nbio_nbif0_gdc_GDCDEC`, base address `0x1400000`, with `regGDC1_SHUB_REGS_IF_CTL`, `regGDC1_NGDC_MGCG_CTRL`, and `regGDC1_NGDC_RESERVED_0`. The last macro's `_BASE_IDX` is outside this chunk.

## Control Flow

There is no executable control flow in this chunk. The effective generated-file flow is declarative:

1. Address-block comments identify the hardware decode block and base address.
2. Each register offset macro is immediately followed by its `_BASE_IDX` selector.
3. Repeated hardware instances are expanded as explicit macro names rather than loops or arithmetic templates.

Runtime control flow is supplied by code outside this header. For example, interrupt setup code may use MSI-X vector offsets, reset code may use `BIF_RST_*` and `DEV0_PF*_FLR_RST_CTRL` offsets, virtualization code may use PF/VF and HostVM/GPUIOV offsets, and GDC code may program SION credit/timeslot registers. This chunk only makes the numeric addresses available to those callers.

## State and Data Semantics

This header has no mutable software state. Its compile-time state is the set of preprocessor symbols it defines.

Hardware state represented by these offsets includes:

- MSI-X state for vectors 173-255: message address low/high, message data, vector control, and PBA registers.
- PCI configuration and shadow state: bridge command/window fields, SUC/SUM indirect index-data registers, and PCIE indirect index/data apertures.
- Strap state: RCC/BIF/DEV/EPF strap registers for internal and BIFDEC1 instances.
- Reset and power-transition state: hard reset, self reset, PF FLR controls, D3hot-to-D0 reset controls, reset interrupt status/masks, D-state values, save/restore controls, and S5 memory power controls.
- BIF/NBIF miscellaneous state: scratch registers, interrupt line controls, VC allocation, BIFC DMA attribute overrides, BME and RCCBIH error logs, broadcast and timeout controls, and performance counter high halves.
- RAS state: BIFL central/leaf RAS controls and status plus IOHUB RAS signaling registers.
- PCIe endpoint/downstream/root-complex state: link and speed controls, LTR message controls, DPA allocation and PME controls, error controls, bus numbering, peer-region mapping, requester ID restore, and XDMA range registers.
- Virtualization and PF/VF state: PF1 indirect access, GPUIOV/HostVM controls, doorbell apertures, HDP coherency controls, address-LUT bypass, and mailbox registers.
- GDC/SION state: DMA/HST request/read-response/write-response burst targets, timeslots, request/data/read-response/write-response pool credit allocation, SION control registers, S2A doorbell entry controls, and early GDC1 control offsets.

The offset values are generated constants, not self-describing access policies. The header does not encode reset values, read/write permissions, sticky status behavior, write-one-to-clear semantics, or sequencing requirements.

## Dependencies and Integration Points

This chunk depends only on the C preprocessor, but it is not useful alone. It must be used with:

- The file-level include guard and earlier macro context from `nbio_4_3_0_offset.h`.
- Matching field definition headers such as `nbio_4_3_0_sh_mask.h` when callers need bit positions or masks within the registers named here.
- AMDGPU register access helpers that interpret `reg...` offsets together with `reg..._BASE_IDX` values.
- The generated register-base tables for base indices 3 and 5. Most NBIO/RCC/BIF/PCIe offsets in this chunk use base index 5, while GDC/SION/GDC1 offsets use base index 3.
- Hardware/firmware documentation or nearby driver code for side effects and ordering, especially reset, interrupt, mailbox, doorbell, RAS, and power-management registers.

The address-block comments show that this chunk crosses several independently decoded hardware regions: PCIe MSI-X, RCC shadow/SUM/strap, BIF reset/misc/RAS, BIF_BX/BIFPFVF, RCC_STRAP2, GDC DMA/HST SION, and GDCDEC. Consumers must not assume one base index or base address applies to the whole range.

## Risks and Edge Cases

- The chunk starts on `regPCIEMSIX_VECT173_MSG_DATA_BASE_IDX`; the matching `regPCIEMSIX_VECT173_MSG_DATA` macro is at line 12435 in the previous chunk. Pairwise validation of offset/base-index macros must merge with the previous range.
- The chunk ends at `regGDC1_NGDC_RESERVED_0`; its `_BASE_IDX` macro appears after line 14910. Pairwise validation of the final GDC1 register must merge with the next range.
- The `nbio_nbif0_bif_misc_pfvf_bif_misc_pfvf_regblk` address block is visible but has no register definitions in this range, which could look like a missing extraction unless adjacent generated data is checked.
- Several macro families are highly regular, such as MSI-X vectors, scratch registers, strap registers, GFX MMIO CAM entries, PF mailbox DW registers, and SION client-lane credit/timeslot registers. Driver code or tooling should still use explicit generated names because gaps, duplicate offsets, and non-monotonic ordering are visible in places.
- Some distinct macros intentionally share offsets, especially in the RCC endpoint DPA allocation/control region around `0x8d6a`-`0x8d72` and the console IOV offset/stride pair at `0x8daf`. A duplicate-offset scan should not automatically treat every duplicate as an error.
- Manual edits to this generated header can silently redirect MMIO accesses to the wrong hardware aperture. The numeric offset and `_BASE_IDX` must remain synchronized.
- Reset, FLR, D3hot/D0, RAS, mailbox, doorbell, HDP flush, and SION credit registers may have hardware side effects. This offset-only header does not identify safe read/modify/write sequences.
- Most of the chunk uses base index 5, but the GDC/SION tail uses base index 3. Code that derives addresses from nearby macros must account for the base-index transition at line 14574.

## Unresolved Cross-Chunk References

- The PCIe MSI-X table begins before this chunk at the `0x10170000` base-address marker and vectors 0-173. Earlier lines are needed to document the full vector table and to pair `regPCIEMSIX_VECT173_MSG_DATA` with the visible `_BASE_IDX`.
- The current range includes PBA registers but not any later consumer-specific MSI-X policy; interrupt allocation, masking, and pending-bit semantics are outside this offset table.
- The `RCC_STRAP1_*` and `RCC_STRAP2_*` families are visible only as offsets. Field definitions, strap reset meanings, and firmware ownership are outside this chunk.
- The `BIF_BX1_*` group spans multiple visible address blocks and overlaps with PF-specific groups. Whole-file research should reconcile these with adjacent chunks and matching shift/mask headers before describing the complete BIF_BX1 register set.
- The `GDC1_NGDC_RESERVED_0` definition is split from its `_BASE_IDX`, and subsequent GDC1 and GDC RAS registers begin after this chunk.
- Runtime call sites that consume these macros, including NBIO initialization, PCIe interrupt setup, reset/FLR handling, RAS handling, virtualization/mailbox setup, HDP coherency programming, and GDC/SION configuration, are outside the requested slice.


### chunk_4a3070c621e1_0007 lines 14911-17355

# Chunk Research: chunk_4a3070c621e1_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 14911-17355

## Scope

This chunk is a generated AMD NBIO 4.3.0 register/configuration offset header slice. It contains only C preprocessor constants and generated `addressBlock` comments. The constants expose MMIO register offsets, PCIe configuration-space offsets, and, for MMIO-style `reg*` symbols, companion `*_BASE_IDX` selector values.

The chunk starts in the middle of `nbio_nbif0_gdc_GDCDEC`: line 14911 is `regGDC1_NGDC_RESERVED_0_BASE_IDX`, while the matching `regGDC1_NGDC_RESERVED_0` offset is on line 14910 outside this range. It ends in the middle of `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` after `cfgBIF_CFG_DEV0_EPF3_1_PCIE_PWR_BUDGET_DATA`; the rest of EPF3 follows after line 17355.

## APIs and Data Surface

This file exports no functions, structs, or runtime APIs. Its public surface is macro data consumed by AMDGPU register/configuration access code after including `nbio/nbio_4_3_0_offset.h`.

Major macro families in this range:

- `regGDC1_*`: tail of GDC1/NGDC control offsets, including reserved registers, doorbell status, ATDMA/S2A miscellaneous controls, early wakeup, and power-gating master/slave controls. These are paired with `*_BASE_IDX 3` values.
- `regGDCSOC_*`: GDC RAS error response, central status, per-leaf control/status registers for leaves 0-4, and leaf 2 miscellaneous controls.
- `regSHUB_*`: SHUB reset controls for PF FLR, GFX/VPU driver reset, link reset, hard/soft reset, SDP port reset, and reset miscellaneous trailer/control.
- `regHST_CLK0_SW*_CL0_CNTL`: two SYSHUB direct clock/control offsets.
- `cfgPSWUSCFG0_1_*`: a PCIe upstream/switch configuration-space block with standard header, bridge window registers, PCIe capabilities, MSI, VC, AER, lane equalization, ACS, multicast, resizing BAR, power budget, DPA, LTR, data-link feature, 16 GT/s PHY, margining, and 32 GT/s link capability/status offsets.
- `cfgBIF_CFG_DEV0_RC1_*`: root-complex configuration-space offsets, including bridge header fields, slot capabilities/status, PCIe/AER/VC/ACS, data-link feature, 16 GT/s, lane margining, and 32 GT/s offsets.
- `cfgBIF_CFG_DEV0_EPF0_1_*`: endpoint function 0 configuration-space offsets. This is the richest endpoint block in the chunk, covering endpoint BARs, MSI/MSI-X, PCIe capabilities, AER, BAR enhanced capability, power budget, DPA, lane equalization, ACS, PASID, multicast, LTR, ARI, SR-IOV, data-link feature, 16 GT/s, margining, VF resize BARs, and 32 GT/s offsets.
- `cfgBIF_CFG_DEV0_EPF0_VF0_1_*` through `cfgBIF_CFG_DEV0_EPF0_VF15_1_*`: sixteen repeated virtual-function configuration-space blocks. Each block exposes a compact endpoint/VF header, BARs, PCIe capability, MSI/MSI-X, vendor-specific and AER offsets, TLP prefix logs, and ARI capability/control.
- `cfgBIF_CFG_DEV0_EPF1_1_*`: endpoint function 1 offsets, similar to EPF0 but ending at VF resize BAR capability/control offsets.
- `cfgBIF_CFG_DEV0_EPF2_1_*`: endpoint function 2 offsets, a smaller endpoint block ending at ARI capability/control.
- `cfgBIF_CFG_DEV0_EPF3_1_*`: beginning of endpoint function 3 offsets through the power-budget data register; this block is incomplete in the requested range.

The `cfg*` offsets are byte offsets within PCI configuration/enhanced configuration space as indicated by repeated `// base address: 0x0` comments. The `reg*` offsets are NBIO register offsets in address blocks with base address `0x1400000`, with `*_BASE_IDX` values selecting the SOC15 register base index.

## Control Flow

There is no executable control flow. Inclusion of this header only makes macro constants available to other C translation units.

The implied runtime flow is external:

1. A driver source includes this offset header, usually with the matching `nbio_4_3_0_sh_mask.h`.
2. Code selects one of these `reg*` or `cfg*` symbols for a hardware register/configuration field.
3. Register helpers such as SOC15 read/write macros, config-space accessors, or generated table code combine the offset with a base index or config-space address.
4. Optional shift/mask constants from the companion header are used to update fields safely.

## State and Hardware Meaning

The chunk models hardware-visible state addresses, not software-owned state.

The early `reg*` blocks describe control and status state for GDC/NGDC, GDC RAS, SHUB reset, and SYSHUB clock/control logic. Names imply hardware state for doorbell visibility, DMA/S2A behavior, power gating, RAS leaf aggregation, per-leaf error status, and reset domains.

Most of the chunk describes PCIe configuration-space layout for NBIO device 0 functions and virtual functions. The visible state includes standard PCI identity/command/status fields, BAR windows, bridge bus and memory windows, capability list pointers, MSI/MSI-X message state, PCIe device/link capability and status, AER status/masks/header logs/TLP prefix logs, ACS, PASID, ARI, SR-IOV VF layout and BAR state, resizable/VF-resizable BAR controls, power budget/DPA controls, multicast controls, data-link feature state, 16 GT/s and 32 GT/s link state, and per-lane equalization or margining state.

Several offsets intentionally alias because PCI capabilities encode different layouts at the same byte position depending on 32-bit versus 64-bit MSI mode. Examples visible here include `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at `0x00a8`, plus `MSI_MASK` and `MSI_MSG_DATA_64` at `0x00ac`, with related pending/mask aliases.

## Dependencies

- The header guard and copyright/license context are outside this line range at the top of `nbio_4_3_0_offset.h`.
- Matching bitfield definitions live in `nbio/nbio_4_3_0_sh_mask.h`; this chunk only gives offsets and base indices.
- Runtime users include at least `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, SMU 13 PPT sources, and DC resource files that include this offset header.
- `reg*` macros depend on AMD SOC15/NBIO register access infrastructure to interpret `*_BASE_IDX` values and address blocks.
- `cfg*` macros depend on PCI/PCIe configuration-space access paths or generated tables that know the device/function context represented by prefixes such as `PSWUSCFG0_1`, `DEV0_RC1`, `DEV0_EPF0_1`, and `DEV0_EPF0_VF15_1`.
- Hardware documentation or generated register metadata is required to interpret values written to multi-bit fields; this chunk only names offsets.

## Risks and Gotchas

- The requested range cuts through register blocks at both ends. Treating line 14911 as a complete `regGDC1_NGDC_RESERVED_0` pair would miss the offset on line 14910, and treating EPF3 as complete would miss all definitions after `PCIE_PWR_BUDGET_DATA`.
- `reg*` offsets and `cfg*` offsets have different address semantics. `reg*` symbols include `*_BASE_IDX` companions and SOC15 register-base selection; `cfg*` symbols are byte offsets under base address `0x0` and do not have `*_BASE_IDX`.
- Many repeated endpoint/VF blocks have near-identical names with only `EPF0`, `EPF1`, `EPF2`, `EPF3`, or `VF0`-`VF15` changing. Scripted consumers can easily select the wrong function while still producing a valid-looking offset.
- Offset aliases in MSI capability layouts are intentional. Deduplicating by numeric offset without preserving macro names can lose mode-specific meaning.
- The VF blocks are deliberately smaller than PF endpoint blocks. Missing SR-IOV, power-budget, DPA, LTR, margining, or 32 GT/s macros in VF blocks should not be assumed to be an extraction error without checking the adjacent generated metadata.
- Some prefixes identify bridge/root-complex style config headers while others identify endpoint headers. Shared names such as `LINK_STATUS`, `DEVICE_CNTL`, and `PCIE_ADV_ERR_CAP_CNTL` do not imply identical capability placement across all blocks.
- Generated `RESERVED` names and hardware reset/RAS controls may have side effects if used by runtime code. This header cannot indicate access permissions, write-one-to-clear behavior, or sequencing constraints.

## Unresolved Cross-Chunk References

- The enclosing `nbio_nbif0_gdc_GDCDEC` block begins before this chunk. The offset for `regGDC1_NGDC_RESERVED_0` is on line 14910, while only its `_BASE_IDX` is in this range.
- Any preceding GDC1 symbols before `regGDC1_NGDC_RESERVED_0_BASE_IDX` are outside this chunk and must be merged from the previous chunk for a complete GDCDEC view.
- `cfgBIF_CFG_DEV0_EPF3_1_*` continues after line 17355; later EPF3 power budget, DPA, ACS/PASID/ARI, and any remaining endpoint capability offsets are not visible here.
- Field masks, shifts, access semantics, and enum values for all named registers/configuration fields are outside this offset header slice.
- Call sites that use these specific late-chunk macros are not visible in this file. The direct includes identify consumers of the header, but exact per-macro usage requires cross-referencing the broader AMDGPU source.


### chunk_e1976eb9a9bc_0008 lines 17356-17381

# Chunk Research: chunk_e1976eb9a9bc_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 17356-17381

## Scope

This chunk is the tail of the generated NBIO 4.3.0 register offset header. It contains preprocessor constants for PCIe configuration-space offsets under `cfgBIF_CFG_DEV0_EPF3_1_*`, followed by blank lines and the closing `#endif` for `_nbio_4_3_0_OFFSET_HEADER`.

The visible definitions describe offsets for PCIe power-management related extended capability structures for device 0, endpoint function `EPF3_1`. There are no functions, structs, enums, inline helpers, executable statements, or local comments in this range.

## APIs And Data Defined

The chunk exports the following compile-time macro API:

- Power Budgeting capability tail: `cfgBIF_CFG_DEV0_EPF3_1_PCIE_PWR_BUDGET_CAP` at `0x024c`.
- Dynamic Power Allocation capability: `PCIE_DPA_ENH_CAP_LIST`, `PCIE_DPA_CAP`, `PCIE_DPA_LATENCY_INDICATOR`, `PCIE_DPA_STATUS`, `PCIE_DPA_CNTL`, and `PCIE_DPA_SUBSTATE_PWR_ALLOC_0` through `_7`, covering offsets `0x0250` through `0x0267`.
- Access Control Services capability: `PCIE_ACS_ENH_CAP_LIST`, `PCIE_ACS_CAP`, and `PCIE_ACS_CNTL` at offsets `0x02a0`, `0x02a4`, and `0x02a6`.
- PASID capability: `PCIE_PASID_ENH_CAP_LIST`, `PCIE_PASID_CAP`, and `PCIE_PASID_CNTL` at offsets `0x02d0`, `0x02d4`, and `0x02d6`.
- ARI capability: `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL` at offsets `0x0328`, `0x032c`, and `0x032e`.

These are offset constants only. They do not provide field masks, default values, base-index macros, or access helpers. The mixed offset spacing is meaningful: some entries advance by dwords, while control/status and substate allocation entries use compact halfword or byte-style config-space offsets.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control-flow element is the closing `#endif`, which terminates the include guard opened near the top of the header.

Typical consumer flow is indirect:

1. An AMDGPU source file includes `nbio/nbio_4_3_0_offset.h`.
2. Code uses selected `reg...` or `cfg...` macros as register or PCIe configuration-space offsets.
3. Register access helpers combine those offsets with the appropriate NBIO access path and hardware base selection.

This specific range does not define branching behavior or sequencing. Any runtime ordering requirements for reading or writing PCIe power-budgeting, DPA, ACS, PASID, or ARI capability registers live in consuming code and hardware documentation, not in this header.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. Its constants identify hardware-visible PCIe configuration-space locations:

- DPA and Power Budgeting entries describe power-management capability structures that may be read by driver code, firmware-facing code, or diagnostic tools.
- ACS, PASID, and ARI entries describe PCIe extended capabilities related to transaction isolation/routing, process address space identifiers, and alternative routing interpretation.
- The final `#endif` preserves the one-definition behavior of the header by closing the include guard.

Incorrect values would not corrupt local C memory by themselves, but they could cause consumers to read or write the wrong PCIe configuration register for this NBIO generation and endpoint-function instance.

## Dependencies

- The header include guard `_nbio_4_3_0_OFFSET_HEADER` is opened earlier in the same file and closed at line 17381.
- In-tree include sites found for this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`, and DC resource files under `display/dc/resource/dcn32*`.
- This offset header is paired with other generated NBIO 4.3.0 headers, especially mask/default headers when consumers need bitfield layout or reset values. This chunk alone only names offsets.
- The macro names are part of a generated AMD register-header contract. Consumers may rely on exact spelling, including `cfgBIF_CFG_DEV0_EPF3_1` and the PCIe capability suffixes.
- A search of the AMDGPU subtree did not find direct references to the exact tail macros in this chunk outside the defining header. That suggests this part of the macro API may be available for generated-table completeness, future consumers, diagnostics, or out-of-tree code.

## Risks And Invariants

- Numeric fidelity is the key invariant. These constants represent PCIe config-space offsets for one specific NBIO generation and function instance; changing a value can silently redirect accesses.
- Macro spelling is also an API. Renaming a macro can break token-pasting, generated tables, or external code even if the numeric value remains correct.
- The offset width and alignment pattern must be preserved. Entries such as `PCIE_DPA_CNTL` at `0x025e`, `PCIE_DPA_SUBSTATE_PWR_ALLOC_*` at `0x0260` through `0x0267`, `PCIE_ACS_CNTL` at `0x02a6`, `PCIE_PASID_CNTL` at `0x02d6`, and `PCIE_ARI_CNTL` at `0x032e` are not all dword-aligned.
- The line range ends the whole file. Accidentally deleting or moving the closing `#endif` would break repeated inclusion safety for the entire `nbio_4_3_0_offset.h` header.
- Because this is generated-style hardware contract data, manual edits risk divergence from AMD's authoritative register database and from sibling ASIC-generation headers.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk define earlier members of the same `cfgBIF_CFG_DEV0_EPF3_1` PCIe capability block, including BAR, Power Budgeting list/data/select, and the start of the Power Budgeting capability.
- The include guard opening, license, address-block headings, and all earlier NBIO register/config offset families are outside this chunk.
- Field masks, reset defaults, and any semantic interpretation for the DPA, ACS, PASID, and ARI register contents are outside this chunk, likely in sibling generated headers or PCIe specification knowledge.
- The runtime accessors that would translate these offsets into actual MMIO/config-space operations are outside this header.
- No following chunk exists within this source file after line 17381; this chunk closes the header.

