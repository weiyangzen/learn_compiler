# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_040dff091966_0001: lines 1-2948
- chunk_484ec93ff24c_0002: lines 2949-5830
- chunk_5459b5b4731d_0003: lines 5831-8703
- chunk_d645b6117e3c_0004: lines 8704-11803
- chunk_57c55a25c124_0005: lines 11804-14999
- chunk_5189f101290b_0006: lines 15000-17887
- chunk_7f48cc715f16_0007: lines 17888-18521

## Synthesized Findings

### chunk_040dff091966_0001 lines 1-2948

# Chunk Research: chunk_040dff091966_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 1-2948

## Scope

This chunk is the opening part of a generated AMD NBIO 2.3 register-default header. It contains the copyright/license prologue, the `_nbio_2_3_DEFAULT_HEADER` include guard, and 2782 value macros ending partway through the SMN-view EPF0 PCIe configuration block at line 2948. There is no executable C code, no types, and no functions; the API surface is the set of preprocessor symbols that other AMDGPU register programming code can include.

## APIs And Data Surface

- Header guard: `_nbio_2_3_DEFAULT_HEADER` starts in this chunk and is not closed here, so the matching `#endif` is in a later chunk.
- Macro naming families:
  - `mm..._DEFAULT`: MMIO-style NBIO register defaults, mainly lines 25-1720.
  - `cfg..._DEFAULT`: PCI configuration-space defaults, mainly lines 379-1719.
  - `smn..._DEFAULT`: SMN-addressed defaults and aliases, starting at line 1721 and continuing past this chunk boundary.
- Address blocks covered in this chunk include:
  - PF/system decode and scratch/index windows: `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`, `nbio_nbif0_bif_bx_SYSDEC`, `nbio_nbif0_syshub_mmreg_syshubdec`.
  - RCC straps, endpoint, downstream, downstream-port, and port defaults for device 0.
  - BIF/BX control, doorbell, BACO, LUT, pad, mailbox, HDP flush, and GPUIOV defaults.
  - GDC and SYSHUB direct defaults, including clock-gated domains.
  - PCIe config defaults for `PSWUSCFG0_0`, `BIF_CFG_DEV0_EPF0_0`, `EPF1_0`, `EPF2_0`, `EPF3_0`, `SWDS`, and the start of SMN `BIF_CFG_DEV0_EPF0`.
  - Reset and RAS blocks for GDC and BIF.
- Important non-zero identity/configuration defaults visible here:
  - AMD vendor ID `0x00001002` appears for endpoint functions and SWDS config blocks.
  - Function device IDs include EPF0 `0x7310`, EPF1 `0xab38`, EPF2 `0x7316`, and EPF3 `0x7314`.
  - Adapter IDs combine device/vendor values, for example `0x73101002`, `0xab381002`, `0x73161002`, and `0x73141002`.
  - PCI capability list pointers and enhanced capability-list defaults define fixed reset-time PCIe capability topology, including PCIe, MSI, VC, AER, BAR, DPA, secondary PCIe, ACS, ATS, PRI/page request, PASID, MC, LTR, ARI, SR-IOV, TPH, DLF, 16GT PHY, margining, and GPUIOV/vendor-specific blocks.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is include-guard gating: if `_nbio_2_3_DEFAULT_HEADER` is already defined, all macro definitions in this header are skipped. Register grouping is conveyed by `// addressBlock:` comments, not by conditional compilation.

## State Model

The chunk encodes reset/default hardware state as constants:

- Most registers default to `0x00000000`, especially scratch, status, log, mailbox, BAR address, counter, and reserved registers.
- Strap defaults describe platform/device identity and PCIe feature availability. Notable strap values include RCC/BIF strap values (`0x00040a00`, `0x00400108`, `0x000a0079`, `0x31130010`), port straps (`0x54228f20`, `0x10221479`, `0x1c6fe009`, `0x5ffff849`, `0xaf800000`), and endpoint function straps.
- Link/power-management defaults include DPA allocations (`0xfa`, `0xc8`, `0x96`, `0x64`, `0x4b`, `0x32`, `0x19`, `0x0a`), LTR control `0x00007468`, BACO exit timers, and power/clock gate controls.
- PCIe lane training defaults are repeated per lane: `0x00007f7f`, `0x00007f00`, `0x000000ff`, `0x000000f0`, and margining lane control `0x00009c38` depending on block/function.
- Reset/RAS defaults include GDC reset controls (`0x0000003b`, `0x00000009`, `0x00100001`), BIF reset controls (`0xb0000055`, `0x000e0648`, `0x80070000`, `0x00104900`), per-PF FLR reset defaults, D3HOTD0 reset defaults, and RAS leaf controls such as `0x00000f61`.
- There are two parallel views of many defaults: earlier `mm`/`cfg` symbols and later `smn` symbols with equivalent or closely related values. Consumers must choose the symbol namespace matching their access path.

## Dependencies

- This header has no `#include` dependencies and introduces only preprocessor constants.
- Downstream code depends on exact macro names from AMD register-generation tooling. The same source tree likely pairs this file with address and shift/mask headers for NBIO 2.3, but those are outside this chunk.
- Consumers need hardware knowledge for interpreting bit fields; this file only supplies raw 32-bit defaults and address-block labels.
- Generated naming and ordering are important dependencies: broad mechanical changes can break code that expects canonical AMDGPU register header symbols.

## Risks

- The file is generated-style data. Manual edits risk desynchronizing defaults from AMD hardware specifications or from sibling address/mask headers.
- Many defaults are security- and virtualization-sensitive: SR-IOV, ATS, PASID, PRI/page request, GPUIOV, BAR resize, doorbell aperture, mailbox, HDP coherency, and RAS/reset values affect device enumeration, isolation, error handling, and virtualization behavior.
- Duplicate-looking symbols across `mm`, `cfg`, and `smn` namespaces are intentional access-path variants, but they raise a review risk: a consumer using the wrong namespace may compile while programming the wrong register path.
- This chunk ends in the middle of the SMN EPF0 PCIe config block after `smnBIF_CFG_DEV0_EPF0_PCIE_ACS_CNTL_DEFAULT`; later capability defaults for that same block are outside the requested range.
- Some generic-looking `smn` names, such as `smnPCIE_F1_DPA_SUBSTATE_PWR_ALLOC_*_DEFAULT`, `smnRCC_RESET_EN_DEFAULT`, and `smnHARD_RST_CTRL_DEFAULT`, could collide conceptually with similarly named defaults in other NBIO versions if headers are mixed incorrectly.

## Unresolved Cross-Chunk References

- The include guard closes after this chunk; the final `#endif` must be checked in a later chunk.
- The SMN `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` block begins at line 2804 and is incomplete at line 2948. Later chunks should cover the remaining EPF0 SMN PCIe capabilities after ACS, likely continuing with ATS, page request, PASID, MC, LTR, ARI, SR-IOV, TPH, DLF, PHY, margining, resize BAR, and GPUIOV defaults based on the earlier `cfgBIF_CFG_DEV0_EPF0_0` pattern.
- This chunk does not show consumers of these macros, so it cannot confirm which defaults are actively programmed by AMDGPU versus retained as generated reference data.
- Address constants and bitfield masks are not present in this default header chunk; resolving actual register offsets and field meanings requires sibling NBIO 2.3 headers in other files or chunks.


### chunk_484ec93ff24c_0002 lines 2949-5830

# Chunk Research: chunk_484ec93ff24c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 2949-5830

## Scope

This chunk is a generated-style register-default header segment for AMD NBIO 2.3 PCIe/BIF configuration space. It contains preprocessor constants only: 2,801 `#define` macros in this line range, each naming a register default value with the `smnBIF_CFG_DEV0_*_DEFAULT` convention. There are no C functions, structs, enums, runtime branches, loops, or data objects with storage.

The chunk begins inside the already-open `DEV0_EPF0` address block, covers complete address blocks for `DEV0_EPF1`, `DEV0_EPF2`, and `DEV0_EPF3`, then covers `DEV0_EPF0` virtual-function blocks from `VF0` through the beginning of `VF23`.

## APIs And Exported Surface

The only API surface visible here is the macro namespace exported by including this header:

- `smnBIF_CFG_DEV0_EPF0_*_DEFAULT`: tail of the EPF0 physical-function defaults, starting at ATS/page-request/PASID and continuing through SR-IOV, 16 GT/s PHY, lane margining, VF resizable BAR, and GPU IOV vendor-specific defaults.
- `smnBIF_CFG_DEV0_EPF1_*_DEFAULT`: full EPF1 defaults. This block identifies AMD vendor ID `0x1002`, device ID `0xab38`, header type `0x80`, capability pointer `0x48`, interrupt pin `0x02`, PCIe capability defaults, SR-IOV-related defaults, 16 GT/s PHY/lane defaults, margining defaults, and GPU IOV vendor-specific mailbox/scheduling/VF framebuffer defaults.
- `smnBIF_CFG_DEV0_EPF2_*_DEFAULT`: full EPF2 defaults. This block uses AMD vendor ID `0x1002`, device ID `0x7316`, PCI class fields `BASE_CLASS=0x0c`, `SUB_CLASS=0x03`, `PROG_INTERFACE=0x30`, interrupt pin `0x03`, MSI message control `0x86`, PCIe/AER/BAR/power/DPA/PASID/ARI/TPH defaults, and a 64-entry `PCIE_TPH_ST_TABLE_*` default table.
- `smnBIF_CFG_DEV0_EPF3_*_DEFAULT`: full EPF3 defaults. This block uses AMD vendor ID `0x1002`, device ID `0x7314`, PCI class fields `BASE_CLASS=0x0c`, `SUB_CLASS=0x80`, interrupt pin `0x04`, MSI message control `0x82`, similar PCIe/AER/BAR/power/DPA/PASID/ARI/TPH defaults, and a 64-entry `PCIE_TPH_ST_TABLE_*` default table.
- `smnBIF_CFG_DEV0_EPF0_VF<N>_*_DEFAULT`: repeated virtual-function defaults for EPF0 `VF0` through `VF22` complete in this chunk, plus partial `VF23`. These blocks expose config-space defaults such as vendor/device IDs, command/status, BARs, adapter ID, capability pointer, PCIe capability, link/device capability, MSI/MSI-X, vendor-specific capability, AER logs, ATS, and ARI.

All names are compile-time constants intended for other generated register headers, driver tables, register initialization code, debug tooling, or validation code that needs ASIC reset/default values by symbolic name.

## Address Block Map

- Lines 2949-3155: continuation of `DEV0_EPF0` from a previous chunk. Covers ATS, page request interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16 GT/s PHY/lane equalization, margining, VF resizable BAR, and GPU IOV vendor-specific defaults.
- Lines 3156-3507: `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, 349 macros.
- Lines 3508-3701: `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, 191 macros.
- Lines 3702-3895: `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, 191 macros.
- Lines 3896-5781: `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` through `vf22_bifcfgdecp`, 79 macros per complete VF block.
- Lines 5782-5830: beginning of `nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp`, 48 macros visible before the chunk ends.

## Control Flow And Layout

There is no executable control flow. The meaningful ordering is declarative and mirrors hardware config-space layout:

- Each `// addressBlock:` marker starts a register-default namespace for one endpoint function or virtual function.
- Inside each block, defaults are ordered like PCI configuration space: vendor/device identity, command/status/class/header fields, BARs, capability pointer, interrupt fields, standard capability blocks, PCIe enhanced capabilities, and optional vendor-specific or feature-specific register sets.
- Capability-list defaults encode linked-list positions or capability metadata as literal bit patterns, for example `PCIE_CAP_LIST_DEFAULT`, `MSI_CAP_LIST_DEFAULT`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT`, `PCIE_BAR_ENH_CAP_LIST_DEFAULT`, `PCIE_PASID_ENH_CAP_LIST_DEFAULT`, and `PCIE_TPH_REQR_ENH_CAP_LIST_DEFAULT`.
- The VF blocks are a fixed repeated template. `VF0` through `VF22` are complete in this chunk and have the same default shape: mostly zeroed identity/control registers, `ADAPTER_ID_DEFAULT=0x73101002`, `CAP_PTR_DEFAULT=0x48`, PCIe cap defaults, link capability defaults, MSI defaults, vendor-specific/AER defaults, ATS defaults, and ARI defaults.

## State And Data Semantics

The state represented here is hardware reset/configuration state, not runtime software state.

- Most control/status defaults are zero, which means this header generally describes disabled or reset state until firmware/driver code programs registers.
- EPF1 has a large GPU IOV vendor-specific area. The visible defaults include interrupt enable/status, reset control, HVVM mailbox dwords, context/total framebuffer/offset/region fields, XGMI peer-to-peer enable, per-VF framebuffer fields for VF0-VF30, and scheduling dwords for UVD, VCE, GFX, and UVD1. The defaults are almost entirely zero except `GPUIOV_OFFSETS_DEFAULT=0x0012000c`.
- EPF0 and EPF1 physical-function blocks include 16 GT/s lane equalization defaults for lanes 0-15, with `*_LANE_<N>_EQUALIZATION_CNTL_16GT_DEFAULT=0x000000f0`, and lane margining control defaults of `0x00009c38`.
- EPF2 and EPF3 include 64-entry TPH steering table defaults, all zero.
- Complete EPF0 VF blocks in this chunk use zero vendor/device IDs while retaining adapter ID `0x73101002`; this suggests these are template/shadow defaults rather than enumerated live PCI functions until SR-IOV/VF setup code enables and populates them.
- AER masks/severity differ between physical endpoint blocks and VF blocks: EPF1/EPF2/EPF3 use uncorrectable mask `0x00400000`, severity `0x00440010`, and correctable mask `0x00006000`, while the visible VF blocks default these AER mask/severity fields to zero.

## Dependencies And Consumers

This chunk has no local `#include` directives and no direct calls. Its dependencies are naming and value contracts shared with the rest of the AMDGPU NBIO register header set:

- Consumers must include this header through the appropriate ASIC register include path and reference exact macro names.
- The companion non-default register-address and bitfield headers for NBIO 2.3 are needed to map these defaults to addresses and field meanings. This file only gives default values.
- The values depend on PCI/PCIe config-space semantics: capability pointers, AER, MSI/MSI-X, BARs, ATS, PASID, ARI, SR-IOV, TPH, LTR, DPA, DLF, 16 GT/s PHY, and margining registers.
- Generated driver code or tables that pair `*_DEFAULT` values with register offsets must preserve the EPF/VF namespace and ordering; the macros themselves do not enforce address correctness.

## Risks

- Because this is a generated macro header, copy/paste or generator drift can silently change hardware defaults without compiler type checking. A wrong hex literal still compiles.
- The repeated VF blocks are large and visually similar. A single out-of-pattern VF default can be missed during review unless checked mechanically.
- Partial chunk boundaries hide context: EPF0 starts before this range, and VF23 continues after this range. Any whole-block summary must merge adjacent chunks before drawing complete conclusions.
- Capability-list and enhanced-capability constants are opaque packed values in this header. Reviewers need companion register specifications or bitfield headers to verify that values such as `0x41010025`, `0x44010026`, `0x4c010027`, or `0x20020000` point to the intended capability chain entries.
- Consumers may treat zero defaults as disabled features, but some zero-valued capability/control fields may be placeholders that firmware or hardware later synthesizes. This chunk alone cannot distinguish reset value, generated placeholder, and runtime-populated shadow state.
- EPF2/EPF3 class and MSI differences are visible but not explained locally. Incorrect assumptions about their device roles could lead to applying EPF1/EPF0-style programming to non-equivalent functions.

## Unresolved Cross-Chunk References

- The `DEV0_EPF0` block is already in progress at line 2949; its vendor/device/class/BAR/base PCIe capability defaults are in the preceding chunk.
- `DEV0_EPF0_VF23` begins at line 5782 but is incomplete at line 5830. Its remaining MSI pending/MSI-X/vendor-specific/AER/ATS/ARI defaults are expected in the next chunk.
- The total EPF0 VF count is not fully visible. This chunk reaches VF23, while the preceding EPF0 GPU IOV physical-function defaults mention per-VF framebuffer fields through VF30. Later chunks may define VF24 and beyond.
- The include guard, license/header comments, and any surrounding generated-file metadata are outside this slice.
- Address offsets and bitfield masks are not in this chunk; they must be resolved from companion `nbio_2_3_*` register headers or earlier/later parts of this file set.


### chunk_5459b5b4731d_0003 lines 5831-8703

# Chunk Research: chunk_5459b5b4731d_0003

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 5831-8703

## Scope

This chunk is a generated AMD NBIO 2.3 register-default header segment. It contains only preprocessor constants named `*_DEFAULT`; there are no C functions, types, runtime branches, or direct register accesses in the chunk. The constants describe reset/default values for PCIe configuration space, MSI/MSI-X structures, PCIe link/control blocks, software reset controls, and virtual-function config blocks.

The range starts in the middle of `nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp` and ends after the first three constants of `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`, so both boundaries require adjacent chunks for a complete per-address-block view.

## APIs and Exposed Symbols

The chunk exposes 2,804 `#define` macros:

- `smn..._DEFAULT` constants for SMN-addressed NBIO/PCIe register defaults, including `smnBIF_CFG_DEV0_EPF0_VF23...VF30_*_DEFAULT`, `smnPCIEMSIX_*_DEFAULT`, `smnPCIEP_*_DEFAULT`, `smnPCIE_*_DEFAULT`, `smnSWRST_*_DEFAULT`, `smnCPM_*_DEFAULT`, and related link/power-management symbols.
- `cfg..._DEFAULT` constants for PCI config-space defaults, including `cfgBIF_CFG_DEV0_SWDS0_*_DEFAULT` and `cfgBIF_CFG_DEV0_EPF0_VF0_0...VF10_0_*_DEFAULT`.

These symbols are companion data for the NBIO 2.3 register offset/header set. For example, this chunk's `cfgBIF_CFG_DEV0_SWDS0_VENDOR_ID_DEFAULT` corresponds to offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`. Direct users should pair a `*_DEFAULT` macro with the matching non-default register address/offset macro from neighboring generated headers.

## Address Blocks Covered

- Partial `nbio_nbif0_bif_cfg_dev0_epf0_vf23_bifcfgdecp` at lines 5831-5861: tail of SMN VF23 defaults, covering MSI pending/MSI-X fields, vendor-specific enhanced capability, AER, ATS, and ARI fields.
- Complete SMN virtual-function blocks `nbio_nbif0_bif_cfg_dev0_epf0_vf24_bifcfgdecp` through `vf30_bifcfgdecp` at lines 5864-6436. Each block has 79 defaults with the same PCI config layout.
- `nbio_nbif0_pciemsix_0_usb_MSIXTDEC` at lines 6438-7462: 256 MSI-X table vectors, each with `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` defaults, all zero.
- `nbio_nbif0_pciemsix_0_usb_MSIXPDEC` at lines 7465-7473: PBA entries `PBA_0` through `PBA_7`, all zero.
- `nbio_pcie0_pswusp0_pciedir_p` at lines 7476-7560: PCIe port/link-control defaults for TX/RX, flow control, link training, lane/link-management masks, equalization, CDR, L1 PM substates, clock gating, and save/restore registers.
- `nbio_pcie0_pciedir` at lines 7562-7700: general PCIe control/status/debug/performance/PRBS/reset/CPM defaults.
- `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp` at lines 7703-7877: SWDS0 PCI config-space defaults, including bridge class codes, PCIe capabilities, MSI, vendor-specific/VC/serial/AER/secondary/ACS/DLF/16GT/margining capability defaults.
- Complete CFG virtual-function blocks `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` through `vf9_bifcfgdecp` at lines 7880-8697. Each block has 79 defaults with the same PCI config layout.
- Partial `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp` at lines 8700-8703: only `VENDOR_ID`, `DEVICE_ID`, and `COMMAND` defaults are inside this chunk.

## Control Flow

There is no executable control flow. Include-time control is also absent in this chunk: no `#if`, `#ifdef`, macro expansion logic, or include guards appear in the requested range. The only ordering semantics are generated-address-block ordering and repeated register-layout ordering within each virtual-function block.

Consumers may use these constants in runtime initialization, reset comparison, diagnostics, register dumps, or generated tables elsewhere, but this chunk itself does not call or configure hardware.

## State and Defaults

Most VF config-space state defaults to `0x00000000`, which means reset/disabled/unprogrammed for BARs, command/status fields, interrupt line/pin fields, error logs, MSI address/data, MSI-X tables, ARI controls, and ATS controls in this generated view.

Repeated VF defaults visible in complete VF blocks include:

- `ADAPTER_ID_DEFAULT = 0x73101002`
- `CAP_PTR_DEFAULT = 0x00000048`
- `PCIE_CAP_LIST_DEFAULT = 0x0000a000`
- `PCIE_CAP_DEFAULT = 0x00000002`
- `LINK_CAP_DEFAULT = 0x00000d04`
- `DEVICE_CAP2_DEFAULT = 0x00010000`
- `LINK_CAP2_DEFAULT = 0x0000001e`
- `MSI_CAP_LIST_DEFAULT = 0x0000c000`
- `MSI_MSG_CNTL_DEFAULT = 0x00000082`
- `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_DEFAULT = 0x11000000`
- `PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT = 0x20020000`
- `PCIE_ATS_ENH_CAP_LIST_DEFAULT = 0x2c000000`

The MSI-X table/PBA defaults are entirely zero for the USB MSI-X decode blocks, so interrupt vector addresses, data payloads, vector controls, and pending bits are not preconfigured by these defaults.

The PCIe control blocks have non-zero defaults that represent hardware reset policy rather than software decisions in this file. Notable values include `smnPCIEP_PORT_CNTL_DEFAULT = 0x06000009`, `smnPCIE_TX_CNTL_DEFAULT = 0x00408000`, `smnPCIE_LC_TRAINING_CNTL_DEFAULT = 0x94009880`, `smnPCIE_LC_LINK_WIDTH_CNTL_DEFAULT = 0xda800006`, `smnPCIE_CNTL_DEFAULT = 0x80811000`, `smnPCIE_CONFIG_CNTL_DEFAULT = 0x0000000f`, and several software-reset defaults such as `smnSWRST_CONTROL_0_DEFAULT = 0x5600ff00` and `smnSWRST_CONTROL_5_DEFAULT = 0xfe20ffff`.

SWDS0 differs from VF blocks because it describes a PCIe bridge/downstream-port style config space: `VENDOR_ID_DEFAULT = 0x00001002`, `SUB_CLASS_DEFAULT = 0x00000004`, `BASE_CLASS_DEFAULT = 0x00000006`, `INTERRUPT_LINE_DEFAULT = 0x000000ff`, `PCIE_CAP_DEFAULT = 0x00000062`, `DEVICE_CNTL_DEFAULT = 0x00002810`, and `LINK_STATUS_DEFAULT = 0x00002001`. It also includes lane equalization defaults for lanes 0-15 set to `0x00007f7f` and margining lane controls for lanes 0-15 set to `0x00009c38`.

## Dependencies

- Depends structurally on generated NBIO 2.3 register address/offset headers, especially `nbio_2_3_offset.h`, for the actual register addresses corresponding to these default values.
- Depends semantically on PCI/PCIe config-space layout and AMD NBIO hardware definitions. Field names such as `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `MSI_MSG_CNTL`, `LINK_CAP2`, `ATS_CNTL`, `SWRST_CONTROL_*`, and `PCIE_LC_*` encode hardware register meaning not described in this default header.
- May be included by AMDGPU driver code or generated register tooling through aggregate ASIC register headers. This chunk does not include any headers itself.

## Risks

- Boundary risk: this chunk begins inside VF23 and ends inside VF10, so treating it as a complete register catalog would drop earlier VF23 defaults and later VF10 defaults.
- Generated-data risk: hand-editing any constant can silently desynchronize the default header from hardware XML/register sources and from matching offset/mask headers.
- Naming risk: SMN VF blocks use names like `smnBIF_CFG_DEV0_EPF0_VF24_*`, while CFG VF blocks use `cfgBIF_CFG_DEV0_EPF0_VF0_0_*`. Consumers must not assume the two prefixes are interchangeable.
- Repetition risk: VF blocks are highly repetitive. Automated consumers should verify index ranges and prefix conventions rather than special-case one VF block.
- Width/meaning risk: all values are emitted as 32-bit hex constants, but some names correspond to narrower PCI config fields. Consumers need the matching offset/mask/shift metadata before interpreting subfields.

## Unresolved Cross-Chunk References

- The start of `smnBIF_CFG_DEV0_EPF0_VF23_*_DEFAULT` is outside this chunk, before line 5831.
- The rest of `cfgBIF_CFG_DEV0_EPF0_VF10_0_*_DEFAULT` continues after line 8703.
- Adjacent chunks are needed to determine whether SMN VF blocks continue before VF23 or after VF30, and whether CFG VF blocks continue beyond VF10.
- Register masks, shifts, and offsets are not in this default header chunk; they must be resolved through sibling generated headers such as `nbio_2_3_offset.h` and related mask/shift headers.


### chunk_d645b6117e3c_0004 lines 8704-11803

# Chunk Research: chunk_d645b6117e3c_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 8704-11803

## Scope

This chunk is a generated-register-default slice of the AMD NBIO 2.3 default header. It contains only preprocessor constants: 2,755 `#define` lines and generated `// addressBlock:` comments. There are no functions, structs, enums, runtime branches, storage objects, or include directives in the requested range.

The visible constants describe default reset/configuration values for SR-IOV virtual-function register spaces under `DEV0_EPF0`. The first half covers PCI configuration-space defaults for VFs 10-30, and the second half covers MMIO/RCC/BIF default registers for VFs 0-23. The chunk starts mid-way through the VF10 PCI config block and ends mid-way through the VF23 BIFPFVFDEC1 block.

## APIs And Data Defined

The exported API surface is macro constants ending in `_DEFAULT`. Consumers can include this header and refer to compile-time reset defaults by symbolic register name.

Macro families visible in this range:

- `cfgBIF_CFG_DEV0_EPF0_VF<n>_0_*_DEFAULT`: PCI configuration-space defaults for virtual functions. The range includes the tail of VF10, complete VF11-VF30 config blocks, and no PF config block.
- `mmBIF_BX_DEV0_EPF0_VF<n>_*_DEFAULT`: NBIO BIF_BX MMIO/BIF defaults for per-VF register apertures.
- `mmRCC_DEV0_EPF0_VF<n>_*_DEFAULT`: RCC defaults for per-VF configuration, doorbell aperture, function identity, and GFX MSI-X state.

The count by macro prefix is:

- `cfgBIF_CFG_DEV0_EPF0_VF*`: 1,656 definitions.
- `mmBIF_BX_DEV0_EPF0_VF*`: 588 definitions.
- `mmRCC_DEV0_EPF0_VF*`: 511 definitions.

The PCI config blocks follow a repeated generated layout. For each complete VF11-VF30 block, the header defines defaults for vendor/device IDs, command/status, revision and class-code bytes, cache/latency/header/BIST, six BARs, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, PCIe capability registers, MSI/MSI-X capability registers, PCIe vendor-specific and AER enhanced capability registers, header/TLP logs, ATS capability/control, and ARI capability/control.

The nonzero PCI config defaults are repeated once per complete visible VF config block:

- `ADAPTER_ID_DEFAULT` is `0x73101002`.
- `CAP_PTR_DEFAULT` is `0x00000048`.
- `PCIE_CAP_LIST_DEFAULT` is `0x0000a000`.
- `PCIE_CAP_DEFAULT` is `0x00000002`.
- `LINK_CAP_DEFAULT` is `0x00000d04`.
- `DEVICE_CAP2_DEFAULT` is `0x00010000`.
- `LINK_CAP2_DEFAULT` is `0x0000001e`.
- `MSI_CAP_LIST_DEFAULT` is `0x0000c000`.
- `MSI_MSG_CNTL_DEFAULT` is `0x00000082`.
- `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_DEFAULT` is `0x11000000`.
- `PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT` is `0x20020000`.
- `PCIE_ATS_ENH_CAP_LIST_DEFAULT` is `0x2c000000`.

The per-VF MMIO/RCC groups repeat for VF0-VF22 completely within this chunk and begin VF23:

- `SYSPFVFDEC`: `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI` defaults, all zero.
- `RCC ... BIFPFVFDEC1`: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`, all zero.
- `BIF_BX ... BIFPFVFDEC1`: BME status, atomic error log, self-ring doorbell GPA aperture base high/low/control, HDP coherency flush controls, GPU HDP flush request/done, BIF transaction-pending status, address LUT bypass, mailbox transmit/receive DWORDs, mailbox control/interrupt control, and VM/HV mailbox defaults. In complete visible groups, only `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` is nonzero, at `0x00000100`.
- `RCC ... BIFDEC2`: GFX MSI-X vector address/data/control defaults for vectors 0-3 plus `GFXMSIX_PBA`. The address/data/PBA defaults are zero, and every visible `GFXMSIX_VECT*_CONTROL_DEFAULT` is `0x00000001`, meaning the default control word has bit 0 set according to the matching field masks.

## Control Flow

There is no runtime control flow. There are also no preprocessor conditionals inside the requested line range. The only ordering is generated register-map order:

1. Finish `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp`.
2. Define complete PCI config defaults for `vf11_bifcfgdecp` through `vf30_bifcfgdecp`.
3. Define complete per-VF SYSPFVFDEC/RCC/BIF_BX/BIFDEC2 default groups for VF0-VF22.
4. Start the VF23 SYSPFVFDEC, RCC BIFPFVFDEC1, and BIF_BX BIFPFVFDEC1 groups, stopping at `BIF_TRANS_PENDING_DEFAULT`.

Runtime behavior is entirely in consumers that include this header, select a register macro, combine it with offsets and masks from companion headers, and perform register accesses through AMDGPU SOC15 helpers.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, take locks, call functions, or mutate driver data.

The constants indirectly describe expected hardware reset/default state. If a consumer uses these macros for reset verification, emulation, initialization comparisons, or generated register tables, incorrect values would affect interpretation of:

- SR-IOV virtual PCI config-space identity and capability layout for VFs 10-30.
- PCIe capability, MSI/MSI-X, AER, vendor-specific, ATS, and ARI defaults exposed to VFs.
- Per-VF doorbell aperture configuration and self-ring doorbell controls.
- RCC memory-size/configuration and IOV function identity defaults.
- HDP coherency flush control/status and BIF transaction-pending status.
- VF mailbox transmit/receive/control defaults used by virtualization paths.
- GFX MSI-X vector address/data/control/PBA default state.

The dominant default value is zero. The notable nonzero values encode capability-list pointers and capability headers in config space, masked MSI-X vector defaults, and self-ring doorbell aperture control defaults.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c` directly includes `nbio/nbio_2_3_default.h`, plus the matching `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h` supplies the register address/offset macros corresponding to these default-value names.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` supplies field shift/mask definitions for interpreting or writing the corresponding register bits.
- AMDGPU SOC15 register helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `WREG32_FIELD15`, and `REG_SET_FIELD` are the likely access path for related NBIO registers in runtime code.
- `nbio_v2_3.c` uses related non-VF NBIO registers for memory size, doorbell aperture enablement, self-ring doorbell configuration, HDP remapping, and interrupt setup. This chunk supplies per-VF defaults for the same broad NBIO/RCC/BIF concepts rather than executable policy.
- The generated register database or ASIC documentation is an external source of truth. This file alone does not prove that any default value matches silicon behavior.

## Risks And Invariants

- Boundary risk: line 8704 starts after the first three VF10 config macros. `cfgBIF_CFG_DEV0_EPF0_VF10_0_VENDOR_ID_DEFAULT`, `DEVICE_ID_DEFAULT`, and `COMMAND_DEFAULT` are immediately before the range, so VF10 is not self-contained in this chunk.
- Boundary risk: line 11803 ends inside `nbio_nbif0_bif_bx_dev0_epf0_vf23_BIFPFVFDEC1`. The rest of VF23 BIF_BX mailbox/address-LUT defaults and the VF23 RCC `BIFDEC2` MSI-X defaults are after this chunk.
- The PCI config blocks are highly repetitive. A one-character VF-number error, capability-name error, or default-value drift can silently associate a valid-looking constant with the wrong virtual function or wrong PCI capability.
- Nonzero capability-list defaults define a chain-like PCI capability topology. Incorrect pointer/header defaults can cause VF PCI config-space enumeration or capability parsing to differ from hardware expectations.
- `ADAPTER_ID_DEFAULT` embeds `0x1002` in the low halfword and appears on every visible VF config block. Any generator or parser should preserve endian interpretation and avoid treating it as an arbitrary decimal constant.
- `GFXMSIX_VECT*_CONTROL_DEFAULT` defaults to `0x00000001` for visible vectors, while address/data defaults are zero. Consumers must use the matching shift/mask header to know whether bit 0 is a mask bit, enable bit, or other control bit.
- `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` is consistently `0x00000100` for visible per-VF BIF_BX groups. This nonzero default is easy to miss because surrounding doorbell base and flush defaults are zero.
- The macro namespace is global after inclusion. Including incompatible ASIC-family NBIO headers in the same translation unit can create redefinition hazards or cause code to use defaults from the wrong ASIC generation.
- Default headers must remain synchronized with offset and shift/mask headers. A correct default value paired with the wrong offset or field mask is still a hardware-programming bug.

## Unresolved Cross-Chunk References

- The file-level license, include guard, and earlier NBIO default blocks are outside this range.
- The beginning of `nbio_nbif0_bif_cfg_dev0_epf0_vf10_bifcfgdecp` is before line 8704.
- PCI config defaults for VF0-VF9 and the earlier part of VF10 are outside this chunk.
- The remainder of VF23 BIF_BX `BIFPFVFDEC1`, including `NBIF_GFX_ADDR_LUT_BYPASS`, mailbox transmit/receive DWORDs, mailbox control/interrupt control, and `BIF_VMHV_MAILBOX`, is after line 11803.
- VF23 RCC `BIFDEC2` MSI-X defaults and later VF per-function blocks continue after this chunk.
- Bit-level semantics for every visible default require `nbio_2_3_sh_mask.h`; this chunk does not define field widths, reserved bits, read-only bits, write-one-to-clear behavior, or polling semantics.
- Actual use of these defaults in reset, virtualization, FLR, doorbell, mailbox, or MSI-X flows must be resolved in AMDGPU NBIO and SR-IOV consumer code, not in this macro-only slice.


### chunk_57c55a25c124_0005 lines 11804-14999

# Chunk Research: chunk_57c55a25c124_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 11804-14999

## Scope

This chunk is a generated AMD NBIO 2.3 register-default header region. It contains preprocessor constants only: `#define <register>_DEFAULT <reset-value>`. There are no C functions, structs, inline helpers, conditionals, or executable statements in this range.

The range covers 2,719 default-value macros across memory-mapped and configuration-space views of NBIF/BIF/RCC/PCIe register blocks. The dominant content is SR-IOV virtual-function register defaults followed by PCIe configuration-space defaults for upstream/downstream/root endpoint-facing blocks.

## APIs And Exposed Constants

The public surface in this chunk is the macro namespace consumed by AMDGPU/NBIO code and generated register access tables. Main macro families:

- `mmBIF_BX_DEV0_EPF0_VF*_..._DEFAULT` and `mmRCC_DEV0_EPF0_VF*_..._DEFAULT`: memory-mapped defaults for EPF0 virtual functions, visible here from the tail of `VF23` through `VF30`.
- `cfgBIF_BX_DEV0_EPF0_VF*_..._DEFAULT` and `cfgRCC_DEV0_EPF0_VF*_..._DEFAULT`: configuration-space aliases/defaults for EPF0 virtual functions, `VF0` through `VF30`.
- `cfgPSWUSCFG0_1_..._DEFAULT`: PCIe upstream switch/configuration defaults.
- `cfgBIF_BX_PF0_MM_*_DEFAULT`: PF0 indirect index/data defaults.
- `cfgSUM_*_DEFAULT`: BIF switch upstream summary/index/data defaults.
- `cfgBIF_CFG_DEV0_SWDS1_..._DEFAULT`: downstream switch/device PCI config defaults.
- `cfgBIF_CFG_DEV0_EPF0_1_..._DEFAULT`: endpoint function 0 PCI config defaults, including SR-IOV and GPUIOV vendor-specific fields.
- `cfgBIF_CFG_DEV0_EPF1_1_..._DEFAULT`: endpoint function 1 PCI config defaults; this block continues past line 14999.

Most macros default to `0x00000000`. Meaningful repeated non-zero defaults include:

- VF doorbell aperture control: `*_DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT` is `0x00000100`.
- VF MSI-X vector control: `*_GFXMSIX_VECT[0-3]_CONTROL_DEFAULT` is `0x00000001`, while vector address/data and PBA defaults remain zero.
- PCI identity/capability fields: AMD vendor ID `0x00001002`, EPF0 device ID `0x00007310`, EPF1 device ID `0x0000ab38`, adapter IDs `0x73101002` and `0xab381002`, interrupt line `0x000000ff`, and interrupt pins `1` or `2`.
- PCIe capability defaults: examples include capability-list pointers such as `0x00006400`, `0x0000a000`, `0x0000c000`, enhanced-capability list encodings such as `0x11000000`, `0x14000000`, `0x20020000`, `0x24000000`, `0x25000000`, `0x27000000`, `0x2a010019`, `0x41010025`, and `0x44010026`.
- Link/equalization defaults: lane equalization values appear as `0x00007f7f`, `0x00007f00`, `0x000000ff`, or `0x000000f0` depending on block and generation-specific capability.
- Error reporting defaults: uncorrectable error masks/severity and correctable error masks are preset in PCIe AER blocks, commonly `0x00400000`, `0x04400000`, `0x00440010`, and `0x00006000`.
- GPUIOV EPF0 vendor-specific offsets default to `0x0012000c`; per-VF framebuffer fields and scheduler/mailbox data words default to zero.

## Control Flow

There is no runtime control flow in the chunk. Ordering is declarative and follows generated hardware address-block order:

1. The chunk begins in the middle of the `VF23` BIFPFVFDEC1 default block, completing mailbox/HDP/doorbell-related defaults.
2. It emits `VF23` RCC MSI-X defaults and then full memory-mapped VF blocks for `VF24` through `VF30`.
3. It repeats the VF register pattern through configuration-space macro families for `VF0` through `VF30`.
4. It switches to PCIe config blocks: upstream `PSWUSCFG0`, PF0 indirect registers, summary registers, downstream `SWDS1`, endpoint function `EPF0`, and the beginning of endpoint function `EPF1`.

The only sequencing dependency is include-time macro availability: code that includes this header can reference the macro constants after preprocessing. There are no side effects.

## State Represented

The macros encode reset/default state for NBIO/NBIF PCIe and virtualization hardware:

- Per-VF MMIO indexing state: `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI` default to zero.
- Per-VF RCC status/config state: error logs, doorbell aperture enable, memory size, reserved config, and IOV function identifier default to zero.
- Per-VF BIF state: bus-master status, atomic error log, selected-ring GPA doorbell base/control, HDP coherency flush request/done controls, transaction-pending status, LUT bypass, mailbox transmit/receive data words, mailbox interrupt control, and VM/HV mailbox defaults.
- Per-VF MSI-X state: four GFX MSI-X vectors per VF with zero address/data and vector control reset to `1`.
- PCIe config-space identity and capability state: standard header fields, BARs, PM, PCIe, MSI/MSI-X, VC, serial number, AER, resizable BAR, power budget, DPA, secondary PCIe, ACS, ATS, PRI, PASID, multicast, LTR, ARI, SR-IOV, TPH, DLF, 16GT PHY, margining, CCIX/ESM, and vendor-specific GPUIOV registers.

## Dependencies

This header depends only on the C preprocessor. It does not include other files in this range, but the macro names are coupled to companion generated headers for the same ASIC/register block, typically address and mask/shift headers with the same register stem and without the `_DEFAULT` suffix.

Consumers are expected to know whether they need `mm*` register access defaults or `cfg*` PCI configuration defaults. The generated names encode hardware topology (`DEV0`, `EPF0`/`EPF1`, `VF*`, `PF0`, `SWDS1`, `PSWUSCFG0`) rather than providing a typed API.

## Risks

- The chunk starts inside the `VF23` memory-mapped BIFPFVFDEC1 block, so a standalone reader can miss that the first lines are the continuation of an address block declared before line 11804.
- The chunk ends inside the `EPF1` PCI config block after `PCIE_LANE_3_EQUALIZATION_CNTL_DEFAULT`; lanes 4-15 and later EPF1 capability defaults are outside this range.
- Generated macro names are long and highly repetitive. Manual edits are high risk because off-by-one VF numbering, prefix swaps (`mm` vs `cfg`), or copied default values could silently change hardware reset assumptions.
- Many defaults are zero, but the non-zero capability-list, interrupt, link, AER, lane equalization, SR-IOV, and GPUIOV values are semantically important. Treating the region as "all zeros" would be incorrect.
- The same conceptual VF registers appear in both memory-mapped and config-space macro families. Downstream code must use the prefix expected by its register access path.

## Unresolved Cross-Chunk References

- Preceding chunk: contains the start of the `VF23` BIFPFVFDEC1 address block and likely the same generated pattern for earlier memory-mapped VFs. The first line here is not an address-block boundary.
- Following chunk: contains the remainder of `cfgBIF_CFG_DEV0_EPF1_1_*` after line 14999, including the rest of lane equalization and later PCIe extended capability defaults.
- Companion generated files are needed to resolve register offsets, bit fields, and masks for these `_DEFAULT` constants. This chunk only provides reset values.
- Runtime use sites in AMDGPU/NBIO initialization or validation code are outside this header; this chunk alone does not show which defaults are programmed, compared, or left as hardware reset state.


### chunk_5189f101290b_0006 lines 15000-17887

# Chunk Research: chunk_5189f101290b_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 15000-17887

## Scope

This chunk is part of a generated AMD NBIO 2.3 register-default header. It contains only preprocessor constants and address-block comments; there are no functions, structs, enums, includes, or executable statements in the requested range.

The range starts in the middle of the `cfgBIF_CFG_DEV0_EPF1_1_*` PCIe extended capability defaults, then defines complete default-value groups for endpoint functions `EPF2` and `EPF3`, and then begins the repeated virtual-function defaults for `EPF0_VF0` through part of `EPF0_VF27`. The final visible line is `cfgBIF_CFG_DEV0_EPF0_VF27_1_PCIE_CORR_ERR_STATUS_DEFAULT`, so the `VF27` address block continues past this chunk.

## APIs And Exports

The exported interface is a set of `#define` macros ending in `_DEFAULT`. Consumers include the header to obtain reset/default values for generated NBIO register symbols. The directly related runtime code is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, which includes this file together with `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.

Visible macro families include:

- Tail of `cfgBIF_CFG_DEV0_EPF1_1_*`: PCIe ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16 GT PHY/equalization, lane margining, VF resize BAR, and GPU IOV vendor-specific mailbox/framebuffer/scheduler defaults.
- Full `cfgBIF_CFG_DEV0_EPF2_1_*`: PCI configuration-space defaults for an AMD endpoint with vendor ID `0x1002`, device ID `0x7316`, class code pieces (`BASE_CLASS` `0x0c`, `SUB_CLASS` `0x03`, `PROG_INTERFACE` `0x30`), PCIe capability defaults, MSI/MSI-X defaults, AER masks/severity, BAR/power budget/DPA/ACS/PASID/ARI/TPH defaults, and TPH steering table entries `0..63`.
- Full `cfgBIF_CFG_DEV0_EPF3_1_*`: similar endpoint-function defaults for device ID `0x7314`, subclass `0x80`, interrupt pin `0x04`, mostly matching EPF2 PCIe/AER/BAR/DPA/PASID/TPH layout but with a different PMI default and MSI message-control default.
- Repeated `cfgBIF_CFG_DEV0_EPF0_VF<N>_1_*` defaults for virtual functions. Fully visible VFs are `VF0` through `VF26`; `VF27` is partial. Each visible VF block has default-zero IDs/status/control fields, an adapter ID of `0x73101002`, capability pointer `0x48`, PCIe capability-list pointer `0xa000`, link capability `0x00000d04`, link capability 2 `0x0000001e`, MSI capability-list pointer `0xc000`, MSI message-control `0x82`, vendor-specific enhanced capability list `0x11000000`, AER enhanced capability list `0x20020000`, ATS enhanced capability list `0x2c000000`, and disabled ARI defaults.

These macros are compile-time constants. They are not type-checked beyond C preprocessor substitution, and their semantic meaning depends on the matching register address and bit-mask definitions in companion generated headers.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is the generated declaration order:

1. Continue an already-open `EPF1` endpoint-function default group from the previous chunk.
2. Start `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` at line 15222 and emit the EPF2 defaults.
3. Start `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` at line 15416 and emit the EPF3 defaults.
4. Start virtual-function blocks at line 15610, with one nearly identical `EPF0_VF<N>` block every 82 source lines through `VF27`.

The ordering matters for generated-header consistency and human diff review, but C compilation does not depend on the ordering of these independent macro definitions unless a later macro of the same name redefines an earlier value. No duplicate definitions are visible in this range.

## State And Data Model

The state represented here is hardware reset/default register content, encoded as 32-bit hexadecimal literals. Most values are zero, indicating disabled features, empty tables, unprogrammed BARs, or clear status registers.

Notable nonzero defaults include:

- EPF1 PCIe capability-chain and feature defaults: enhanced capability list identifiers such as ACS `0x2b000000`, ATS `0x2c000000`, page request `0x2d000000`, PASID `0x2f000000`, SR-IOV `0x37000000`, TPH requester `0x40000000`, data link feature `0x41010025`, 16 GT PHY `0x44010026`, and margining `0x4c010027`.
- EPF1 lane defaults: Gen3 equalization controls use `0x00007f00`, 16 GT equalization controls use `0x000000f0`, and margining lane controls use `0x00009c38`.
- EPF1 and endpoint BAR defaults: resize/BAR1 control uses `0x00000020`; most other BAR controls are zero.
- EPF1 GPU IOV offsets default to `0x0012000c`; per-VF framebuffer and scheduler/mailbox defaults are zero.
- EPF2/EPF3 PCI identity and class defaults expose AMD vendor ID `0x1002`, adapter IDs combining the device ID and vendor ID, PCI capability pointers, PCIe link capability values, AER masks, and TPH table defaults.
- VF blocks model unconfigured virtual PCI functions: identity fields are zero, but adapter ID, capability pointers, link capabilities, MSI capability metadata, vendor-specific/AER/ATS enhanced capability pointers, and PCIe capability identifiers remain present.

There is no mutable software state in the file. Runtime state changes happen in consumers that read or write hardware registers using offsets and masks from companion headers.

## Dependencies

This chunk depends on the header guard and license/header prologue earlier in `nbio_2_3_default.h`. It also depends semantically on adjacent generated files:

- `nbio_2_3_offset.h` maps the same register names to offsets and base indices.
- `nbio_2_3_sh_mask.h` maps register fields to shifts and masks.
- `nbio_v2_3.c` includes all three headers and provides the runtime AMDGPU NBIO operations that read, write, and field-update NBIO registers.

The macro names follow generated AMD register naming conventions: `cfgBIF_CFG_DEV0` identifies PCI/BIF configuration space for device 0, `EPF<N>` identifies endpoint functions, `VF<N>` identifies SR-IOV virtual functions, and the `_DEFAULT` suffix distinguishes reset/default values from offsets or bit masks.

## Risks And Edge Cases

- Because this is generated register data, manual edits are risky. A one-digit change can silently alter a hardware default used by diagnostics, reset programming, or register comparison code.
- The repeated VF blocks are visually easy to misreview. `VF0` through `VF26` are complete in this chunk, while `VF27` is truncated by the chunk boundary; any merged report must avoid treating the visible `VF27` subset as a complete block.
- EPF1 begins before this chunk. The range starts at lane 4 equalization control and omits earlier EPF1 identity, standard PCI capability, DPA, and lane 0-3 equalization defaults.
- Many enabled-looking enhanced capability-list values coexist with zero capability/control fields. This likely reflects capability-chain layout metadata, not necessarily enabled runtime functionality.
- There is no local validation that default values match the companion offset/mask tables. Consistency must be preserved by the upstream register-generation process or by cross-checking neighboring generated headers.
- The macros are untyped integer literals. Call sites must use the correct register width and should not infer signedness from the literal spelling.

## Unresolved Cross-Chunk References

- Previous chunks contain the beginning of `cfgBIF_CFG_DEV0_EPF1_1_*`, including the address-block marker and earlier PCIe capability defaults. Those are needed to summarize EPF1 as a whole.
- Later chunks contain the rest of `EPF0_VF27` and likely additional `EPF0_VF<N>` blocks after `VF27`. The complete VF count and any final virtual-function pattern differences are not visible here.
- Any whole-file report should correlate these `_DEFAULT` values with the matching offsets in `nbio_2_3_offset.h` and masks in `nbio_2_3_sh_mask.h`; this chunk alone does not expose register addresses or field layouts.
- Actual runtime use is outside this header. `nbio_v2_3.c` includes the file, but this chunk does not show which of these specific endpoint-function or VF default macros are referenced by compiled code versus retained as generated register metadata.


### chunk_7f48cc715f16_0007 lines 17888-18521

# Chunk Research: chunk_7f48cc715f16_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`
Line range: 17888-18521

## Scope

This chunk is the final slice of the generated NBIO 2.3 default-value header. It contains C preprocessor constants for reset/default values of PCIe/NBIO configuration registers and closes the `_nbio_2_3_DEFAULT_HEADER` include guard at line 18521.

The range is data-only. It defines 581 `#define` constants and contains no functions, structs, enums, inline helpers, runtime branches, or assignments. Most constants are `cfg..._DEFAULT` names for PCI configuration-space or NBIO config-space registers; the paired address constants and bitfield masks live in the companion `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h` headers.

## APIs And Data Defined

- The public surface is generated macro data named `cfg<REGISTER>_DEFAULT`, each expanding to a 32-bit or smaller hexadecimal default value.
- The chunk starts in the middle of the `nbio_nbif0_bif_cfg_dev0_epf0_vf27_bifcfgdecp` address block, covering only the tail of VF27 PCIe AER/TLP/ATS/ARI defaults.
- Complete VF config blocks are visible for `VF28`, `VF29`, and `VF30` under `nbio_nbif0_bif_cfg_dev0_epf0_vf*_bifcfgdecp`.
- Each complete VF block has the same register shape: PCI identity/header defaults, BAR defaults, adapter ID, capability pointer, PCIe capability defaults, MSI/MSI-X defaults, vendor-specific extended capability defaults, AER status/mask/log defaults, ATS defaults, and ARI defaults.
- The repeated VF blocks use mostly zero defaults. Notable nonzero values include `ADAPTER_ID_DEFAULT 0x73101002`, `CAP_PTR_DEFAULT 0x00000048`, `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `LINK_CAP_DEFAULT 0x00000d04`, `DEVICE_CAP2_DEFAULT 0x00010000`, `LINK_CAP2_DEFAULT 0x0000001e`, `MSI_CAP_LIST_DEFAULT 0x0000c000`, `MSI_MSG_CNTL_DEFAULT 0x00000082`, `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_DEFAULT 0x11000000`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST_DEFAULT 0x20020000`, and `PCIE_ATS_ENH_CAP_LIST_DEFAULT 0x2c000000`.
- Later address blocks define defaults for shadow PCI bridge registers, PF system MM index/data windows, system/SBIOS/BIOS scratch registers, interrupt controls, GFX MMIO register CAM remap registers, syshub index/data registers, RCC strap registers, endpoint/downstream PCIe controls, RCC GPUIOV and peer settings, BIF BX registers, PF mailbox and doorbell self-ring aperture defaults, GDC/A2S/NGDC settings, and four GFX MSI-X vector-table defaults plus PBA.

Visible address blocks in this chunk:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf28_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf29_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf30_bifcfgdecp`
- `nbio_nbif0_rcc_shadow_reg_shadowdec`
- `nbio_nbif0_bif_bx_pf_SYSPFVFDEC`
- `nbio_nbif0_bif_bx_SYSDEC`
- `nbio_nbif0_syshub_mmreg_syshubdec`
- `nbio_nbif0_rcc_strap_BIFDEC1`
- `nbio_nbif0_rcc_ep_dev0_BIFDEC1`
- `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`
- `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`
- `nbio_nbif0_rcc_dev0_epf0_BIFPFVFDEC1[13440..14975]`
- `nbio_nbif0_rcc_dev0_BIFDEC1`
- `nbio_nbif0_bif_bx_BIFDEC1`
- `nbio_nbif0_bif_bx_pf_BIFPFVFDEC1`
- `nbio_nbif0_gdc_GDCDEC`
- `nbio_nbif0_rcc_dev0_epf0_BIFDEC2`

## Control Flow

There is no direct control flow in this chunk. The preprocessor constants influence behavior only when included by C code that compares, initializes, restores, or documents NBIO register reset values.

The observed consumer path is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c` includes this header along with `nbio_2_3_offset.h` and `nbio_2_3_sh_mask.h`.
2. Runtime code uses `mm...`/`cfg...` register identifiers from the offset header and field definitions from the mask header with MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15`, `REG_SET_FIELD`, and `SOC15_REG_OFFSET`.
3. Default macros from this header provide generated reset-value constants for the same register namespace. The chunk itself does not show direct use sites for these specific macros, but name alignment with the offset and mask headers is required for any generated table, diagnostic, or reset-default consumer.

Because no executable code is present, there are no chunk-local loops, branches, locking rules, error paths, or call chains to analyze.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- The constants describe reset/default state for NBIO, BIF, RCC, GDC, PCIe endpoint/downstream, virtual-function config, doorbell, mailbox, scratch, interrupt, strap, and MSI-X related registers.
- VF28-VF30 defaults define an SR-IOV-style virtual function config-space image where most writable state starts cleared while capability-list pointers and advertised PCIe/MSI/AER/ATS metadata have fixed nonzero reset values.
- RCC strap defaults encode hardware identity and link/feature strap state. Examples include `cfgRCC_DEV0_EPF0_STRAP0_DEFAULT 0x30007310`, `cfgRCC_DEV0_EPF1_STRAP0_DEFAULT 0x3000ab38`, and several nonzero port strap defaults.
- Doorbell and aperture-related defaults are mostly disabled or zeroed, except `cfgBIF_BX_PF_DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT 0x00000100`, which is the reset value consumers must account for before enabling self-ring doorbells.
- BIF address LUT defaults map entries 0-15 to their matching numeric values, forming a simple identity-like initial mapping.
- GDC/A2S/NGDC defaults include nonzero control values such as `cfgA2S_CNTL_CL0_DEFAULT 0x02a80540`, `cfgA2S_CPLBUF_ALLOC_CNTL_DEFAULT 0x11100001`, and `cfgNGDC_PG_MISC_CTRL_DEFAULT 0x14006000`.
- The visible MSI-X vector controls default to `0x00000001` for vectors 0-3, while vector addresses and message data default to zero and the PBA defaults to zero.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c` directly includes this default header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h` supplies matching register-address macros for names in this chunk, for example `cfgBIF_CFG_DEV0_EPF0_VF30_1_*`, `cfgRCC_BIF_STRAP0`, `cfgBIF_BX_PF_DOORBELL_SELFRING_GPA_APER_*`, `cfgA2S_CNTL_CL0`, and `cfgRCC_DEV0_EPF0_GFXMSIX_*`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h` supplies field masks and shifts for register fields used by NBIO code.
- Runtime access depends on AMDGPU SOC15 register helpers and `amdgpu_device` state in `nbio_v2_3.c`.
- PCIe, SR-IOV, doorbell, HDP flush, interrupt, and memory-controller access code in AMDGPU depends on the same NBIO register namespace, even when it uses offsets and masks rather than these default values directly.

## Risks And Invariants

- This is generated hardware contract data. Numeric default values should not be hand-edited unless the ASIC register database or generated source is intentionally changed.
- Macro names must remain synchronized with the offset and mask headers. Consumers may rely on token-pasting or generated table joins between `<register>`, `<register>_DEFAULT`, masks, and shifts.
- The chunk begins mid-address-block. A checker looking only at this range must not conclude that VF27 is incomplete in the full file; only the tail of VF27 is assigned to this chunk.
- The chunk ends at the file footer and includes the closing `#endif`. Removing or duplicating that line would break the include guard for the full header.
- Repeated VF28-VF30 blocks are intentionally near-identical. A deduplication or copy-paste cleanup could accidentally remove distinct VF-numbered macros that compile-time consumers need.
- Many defaults are zero because the hardware resets disabled, clear, or unprogrammed. Zero-value repetition is not evidence of dead data.
- Nonzero capability-list and strap defaults are especially sensitive: changing values like VF `CAP_PTR`, `MSI_MSG_CNTL`, `PCIE_ATS_ENH_CAP_LIST`, RCC straps, doorbell aperture control, or MSI-X vector control can alter how software interprets PCIe capabilities or initial NBIO state.
- Some adjacent `cfg...` and earlier-file `mm...` default namespaces represent overlapping register concepts through different access paths. Treat prefix differences as part of the generated API, not style noise.

## Unresolved Cross-Chunk References

- The start and full context of the `VF27` address block are in the preceding chunk; this chunk only sees its final PCIe error/log/ATS/ARI defaults.
- Earlier chunks define the include guard opening, license, and large portions of the same header's `mm..._DEFAULT` and `cfg..._DEFAULT` namespaces.
- Field-level semantics require `nbio_2_3_sh_mask.h`; default values alone do not identify which bits are reserved, enable bits, size fields, or status bits.
- Absolute register locations require `nbio_2_3_offset.h`; this chunk only supplies default values, not addresses.
- The generator or ASIC register database that produced the defaults is outside the repository slice, so the reason for specific reset values and block ordering cannot be verified from this chunk alone.

