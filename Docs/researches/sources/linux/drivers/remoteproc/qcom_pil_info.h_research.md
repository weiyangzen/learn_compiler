# Research: sources/linux/drivers/remoteproc/qcom_pil_info.h

## Purpose
This header declares the Qualcomm PIL relocation-info storage API used by remoteproc image loaders to publish loaded firmware location metadata.

## Important APIs/data structures
The single exported declaration is `qcom_pil_info_store(const char *image, phys_addr_t base, size_t size)`, which records an image name, physical base, and size in the shared PIL relocation information region.

## Control flow
The header has no executable logic. Callers invoke the declared function after image load or relocation, while `qcom_pil_info.c` handles lazy mapping and table updates.

## Dependencies
It includes `linux/types.h` for `phys_addr_t` and `size_t`. It does not expose the internal table layout, keeping callers independent of the IMEM entry format.

## Integration points
Qualcomm remoteproc/PIL drivers include this header when they need to publish firmware memory ranges for crash analysis tools or firmware consumers that read the PIL relocation info region.

## Risks
The API does not define ownership or lifetime of records beyond the implementation behavior. Callers must pass short, stable image identifiers because the backing table stores only eight name bytes.

## Test/build signals
Build validation is successful inclusion by Qualcomm loader drivers. Runtime validation is delegated to `qcom_pil_info_store()` updating the IMEM table and returning success or a meaningful errno.
