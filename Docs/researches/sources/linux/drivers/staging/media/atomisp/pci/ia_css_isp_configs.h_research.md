# Research: sources/linux/drivers/staging/media/atomisp/pci/ia_css_isp_configs.h

## Purpose
This header declares the generated ISP kernel configuration helper interface and the memory-offset structures used when CSS copies host configuration into ISP DMEM parameter blocks.

## Important APIs/Data Structures
Declared APIs are `ia_css_configure_iterator`, `ia_css_configure_copy_output`, `ia_css_configure_crop`, `ia_css_configure_fpn`, `ia_css_configure_dvs`, `ia_css_configure_qplane`, `ia_css_configure_output0`, `ia_css_configure_output1`, `ia_css_configure_output`, `ia_css_configure_raw`, `ia_css_configure_tnr`, `ia_css_configure_ref`, `ia_css_configure_vf`. Important data structures are `ia_css_configuration_ids`, `ia_css_config_memory_offsets`. The header includes the kernel-specific host configuration contracts for crop, DVS, FPN, OB, output, qplane, raw, ref, S3A, TNR, VF, and iterator configuration.

## Control Flow
The header is declarative. Callers select the helper matching the kernel they need to configure, pass a prepared `struct ia_css_binary`, and pass the host-side configuration object named in the helper signature. The implementation in the companion C file performs offset lookup and copy.

## Dependencies
The direct dependencies are `isp/kernels/crop/crop_1.0/ia_css_crop.host.h`, `isp/kernels/dvs/dvs_1.0/ia_css_dvs.host.h`, `isp/kernels/fpn/fpn_1.0/ia_css_fpn.host.h`, `isp/kernels/ob/ob_1.0/ia_css_ob.host.h`, `isp/kernels/output/output_1.0/ia_css_output.host.h`, `isp/kernels/qplane/qplane_2/ia_css_qplane.host.h`, `isp/kernels/raw/raw_1.0/ia_css_raw.host.h`, `isp/kernels/ref/ref_1.0/ia_css_ref.host.h`, `isp/kernels/s3a/s3a_1.0/ia_css_s3a.host.h`, `isp/kernels/tnr/tnr_1.0/ia_css_tnr.host.h`, `isp/kernels/vf/vf_1.0/ia_css_vf.host.h`, `isp/kernels/iterator/iterator_1.0/ia_css_iterator.host.h`, `isp/kernels/copy_output/copy_output_1.0/ia_css_copy_output.host.h`, `ia_css_stream.h`, `ia_css_binary.h`. These are generated or kernel-specific CSS host headers that define the configuration payload types and destination ISP config structures.

## Integration Points
CSS pipeline and binary setup code include this header before filling configuration parameter memory. The declarations must stay synchronized with generated memory-offset metadata and the generated implementation.

## Risks
Because this is generated glue, declaration drift from the implementation or from kernel host config headers causes compile errors or, worse, wrong payloads being copied to firmware memory. The number and order of configuration ids are firmware-facing assumptions.

## Test/Build Signals
Build coverage should compile this header with the generated implementation and all included kernel config headers. Runtime validation should configure each declared kernel on a binary that provides the corresponding DMEM section.
