# Research: sources/linux/drivers/staging/media/ipu3/ipu3-css-fw.h

## Purpose

`ipu3-css-fw.h` declares the IPU3 firmware file format and the firmware helper functions implemented in `ipu3-css-fw.c`. It is the bridge between an on-disk firmware image and the CSS driver structures that use firmware binaries for bootloader, SP/SP1, ISP, and accelerator execution.

The header defines firmware filenames, firmware binary types, per-binary metadata structures, memory-offset tables for ISP parameters/config/state, SP and bootloader symbol offsets, and the top-level firmware header layout.

## Important APIs/Data Structures

Firmware filenames are declared as `IMGU_FW_NAME`, `IMGU_FW_NAME_20161208`, and `IMGU_FW_NAME_IPU_20161208`. `imgu_css_fw_init` tries these names in compatibility order.

`enum imgu_fw_type` identifies binary roles: SP, SP1, ISP, bootloader, and accelerator firmware. `enum imgu_fw_acc_type` classifies accelerator binaries as normal, output, viewfinder, or standalone.

`struct imgu_fw_isp_parameter` is the basic offset/size descriptor for a parameter inside an ISP memory region. It is used by `imgu_fw_param_memory_offsets`, `imgu_fw_config_memory_offsets`, and `imgu_fw_state_memory_offsets` to describe firmware-provided locations for DMEM and VMEM parameter, config, and state blocks.

`union imgu_fw_all_memory_offsets` stores parameter-class offset-table pointers. `struct imgu_fw_binary_xinfo` combines the SP-visible `imgu_abi_binary_info` with host-only metadata such as accelerator type, supported output and viewfinder formats, output pin count, xmem address, blob index, memory offsets, and linked-list pointer.

`struct imgu_fw_sp_info` and `struct imgu_fw_bl_info` name firmware offsets that the host must use for SP communication, bootloader DMA commands, software state polling, TLB invalidation, queues, command areas, and entry points. `union imgu_fw_union` selects the appropriate metadata for each firmware type.

`struct imgu_fw_info` is the per-binary firmware header entry. It includes type, type-specific info, `imgu_abi_blob_info`, dynamic loading fields, a firmware handle, and ISP memory initializer segments. `struct imgu_fw_bi_file_h` is the file header with version string, binary count, and file-header size. `struct imgu_fw_header` is the top-level variable-length structure containing the file header followed by `binary_header[]`.

The declared functions are `imgu_css_fw_init`, `imgu_css_fw_cleanup`, `imgu_css_fw_obgrid_size`, and `imgu_css_fw_pipeline_params`.

## Control Flow

The header itself has no executable control flow, but its structures define how firmware initialization proceeds. The driver reads `imgu_fw_header`, iterates over `binary_header[]`, dispatches validation by `enum imgu_fw_type`, uses the blob descriptors to locate firmware code/data sections, records SP/bootloader communication offsets, and maps each blob for device access.

Parameter lookup flows through `imgu_fw_isp_parameter`: a caller asks for a class/memory parameter block, and the implementation checks the descriptor against `imgu_abi_isp_param_segments` before returning the offset inside a binary parameter buffer.

## Dependencies

This header relies on types and constants from `ipu3-abi.h`, although it does not include that header directly in the visible text here. It references `u32`, `u64`, `size_t`, `__aligned`, `IMGU_ABI_PARAM_CLASS_NUM`, `IMGU_ABI_FRAME_FORMAT_NUM`, `struct imgu_abi_binary_info`, `struct imgu_abi_blob_info`, `struct imgu_abi_isp_param_segments`, `enum imgu_abi_param_class`, and `enum imgu_abi_memories`.

It also forward-depends on `struct imgu_css` for function prototypes. Include order must therefore provide kernel integer/alignment definitions, ABI definitions, and the CSS structure declaration before this header's declarations are used in C files.

## Integration Points

`ipu3-css-fw.c` is the direct implementation consumer of every declaration in this header. Other CSS files use the exported functions and fields populated in `struct imgu_css` after firmware initialization.

The firmware image installed under `/lib/firmware` or equivalent must match these structures exactly. The driver interprets the firmware bytes as `struct imgu_fw_header` and `struct imgu_fw_info` entries, so these definitions are also an implicit file-format specification.

The header integrates with `ipu3-abi.h` through embedded ABI structures. Firmware binary info uses `imgu_abi_binary_info`; blob sections use `imgu_abi_blob_info`; memory initialization ranges use `imgu_abi_isp_param_segments`; and parameter lookup uses ABI parameter class and memory enums.

## Risks

The largest risk is firmware file-format incompatibility. Changing any packed/aligned field in the firmware header structures without regenerating matching firmware would make the loader parse wrong offsets, sizes, or type-specific metadata.

The header has implicit include-order requirements because it references ABI and CSS symbols without including all providers itself. That is workable inside the current driver include graph but fragile if reused from a new translation unit without the expected prior includes.

Several fields are host pointers or firmware addresses represented as fixed-width integers. Mixing host virtual addresses, CSS virtual addresses, firmware pointers, and file offsets is easy; the surrounding code must preserve the distinction between `imgu_fw_ptr`, `imgu_addr_t`, `u64` pointer fields, and blob-relative offsets.

`IMGU_ABI_MAX_BINARY_NAME`, format-count limits, and memory-offset table sizes are enforced in the implementation. Any future extension of the firmware format must update both this header and validation logic together.

## Test/Build Signals

Build signals include successful compilation of `ipu3-css-fw.c` and any other CSS files that include this header after `ipu3-abi.h` and CSS type declarations. Missing type errors point to include-order or ABI coupling issues.

Runtime signals include firmware loading with one bootloader, one SP, one SP1, and valid ISP binaries; accepted memory-offset tables for parameter/config/state classes; and successful parameter lookup through `imgu_css_fw_pipeline_params`. Firmware compatibility can be checked by loading each supported firmware filename and confirming that `imgu_css_fw_init` validates the headers and maps all blobs without reaching the bad-firmware path.
