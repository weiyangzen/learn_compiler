# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_regs.h

## Purpose
`hclgevf_regs.h` is the small public header for HNS3 VF register dump helpers. It declares the register dump length and fill functions used by the VF AE operations table.

## Important APIs/data structures
The header forward-declares `struct hnae3_handle` and declares `hclgevf_get_regs_len(struct hnae3_handle *handle)` plus `hclgevf_get_regs(struct hnae3_handle *handle, u32 *version, void *data)`. It intentionally hides the TLV/header dump layout, which is private to `hclgevf_regs.c`.

## Control flow
There is no runtime control flow in this header. It establishes the compile-time contract that callers first query dump length and then request register serialization into a caller-provided buffer while receiving the firmware version through `version`.

## Dependencies
The file depends only on `<linux/types.h>` and the opaque HNAE3 handle type. This keeps register dump declarations lightweight for inclusion by `hclgevf_main.c` and any sibling implementation needing the interface.

## Integration points
`hclgevf_main.c` includes this header and installs the two functions into `struct hnae3_ae_ops`. The implementation includes this header to keep declarations and definitions aligned.

## Risks
The main risk is API drift between the declaration and the HNAE3 ops signature. Since the dump buffer format is not exposed here, tooling must rely on the implementation's TLV format rather than this header for parsing details.

## Test/build signals
Successful build of `hclgevf_main.c` and `hclgevf_regs.c` verifies signature compatibility. Runtime register dump support validates that callers use `hclgevf_get_regs_len()` before `hclgevf_get_regs()`.
