# Research: sources/linux/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr.h

## Purpose
`s5p_mfc_opr.h` defines the version-neutral hardware abstraction for the MFC driver. It describes the register-address table used by newer hardware, the function-pointer table used by common code, and the shared buffer allocation helper prototypes.

## Important APIs/Data Structures
- `struct s5p_mfc_regs` is a large table of `void __iomem *` register pointers grouped into common codec, decoder, and encoder registers. Some members are annotated as v7/v8/v10/v12-only.
- `struct s5p_mfc_hw_ops` is the driver’s hardware callback table: buffer allocation/release, DPB/source-size calculation, stream/frame-buffer programming, run scheduling, interrupt clearing, status reads, error decoding, image/DPB metadata reads, crop/tag reads, and scratch-size reads.
- `s5p_mfc_init_hw_ops()` and `s5p_mfc_init_regs()` install the correct operation and register tables.
- `s5p_mfc_alloc_priv_buf()`, `s5p_mfc_release_priv_buf()`, `s5p_mfc_alloc_generic_buf()`, and `s5p_mfc_release_generic_buf()` provide shared private-memory helpers.

## Control Flow
This header has no executable flow, but its table shapes determine the runtime dispatch path: common encoder/decoder/core code calls through `dev->mfc_ops`, and v6+ operation code dereferences `dev->mfc_regs` instead of hard-coded register offsets.

## Dependencies
It includes `s5p_mfc_common.h` for device, context, and private-buffer structures. The register table depends on Linux I/O memory annotations and the operation table depends on MFC context/device type definitions.

## Integration Points
`s5p_mfc_opr.c` fills the tables. `s5p_mfc_opr_v5.c` and `s5p_mfc_opr_v6.c` implement the callbacks. Encoder and decoder V4L2 paths call the ops through `s5p_mfc_hw_call()`, keeping most higher-level code independent from register layout differences.

## Risks
The table is a cross-version ABI inside the driver: adding an operation or register pointer requires updates in all providers and users. NULL register fields are valid for unsupported hardware generations, so v6+ code must gate accesses with version checks. Mis-mapped registers can silently program the wrong hardware function.

## Test/Build Signals
Build catches missing function-pointer fields in initializers when the structure changes. Runtime signals include successful v5 and v6+ decode/encode startup, correct register programming on each hardware generation, and no NULL dereferences for version-specific register members.
