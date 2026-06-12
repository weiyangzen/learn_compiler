# Research: sources/linux/drivers/crypto/intel/qat/qat_common/icp_qat_uclo.h

## Purpose
Defines the firmware object formats, parser-side bookkeeping structures, image authentication metadata, and microcode layout constants used to load QAT AE firmware objects.

## Important APIs/data structures
This header is dominated by format constants for UOF/SUOF/MOF/CSS images plus a large family of parser and object structs such as `struct icp_qat_uclo_page`, `struct icp_qat_uclo_region`, `struct icp_qat_uclo_aeslice`, `struct icp_qat_uclo_aedata`, `struct icp_qat_uclo_objhandle`, `struct icp_qat_uof_filehdr`, `struct icp_qat_uof_image`, `struct icp_qat_suof_handle`, `struct icp_qat_fw_auth_desc`, and `struct icp_qat_css_hdr`. It also defines firmware-auth sizing macros like `ICP_QAT_CSS_FWSK_MODULUS_LEN()` and AE mode decoders such as `ICP_QAT_CTX_MODE()`.

## Control flow
The file itself does not execute, but it defines the data model for firmware-loading control flow: parse object headers and string tables, map image pages to AE slices and contexts, stage init-memory data, validate CSS or dual-sign authentication metadata, and track loaded microcode placement inside ustore.

## Dependencies
This header is largely self-contained and is later wrapped by loader-handle and HAL code.

## Integration points
Consumed by firmware parser/loader code and by `icp_qat_fw_loader_handle.h`. It is orthogonal to transport and crypto request paths, but it is essential for getting accelerator microcode loaded before those paths can function.

## Risks
The structures mirror on-disk firmware formats and authentication headers, so packing and size calculations are highly sensitive. The file also carries chip-generation differences and dual-sign authentication support, making partial or outdated parsing logic risky.

## Test/build signals
Build signals are straightforward because this is a definitions header. Runtime signals include successful firmware image parsing, valid authentication metadata handling, and correct AE image placement during load.
