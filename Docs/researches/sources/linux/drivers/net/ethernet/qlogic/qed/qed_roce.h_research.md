# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_roce.h

## Purpose
`qed_roce.h` declares RoCE-specific hooks used by the common QED RDMA layer.

## Important APIs/Data Structures
- `qed_roce_dpm_dcbx()` updates DPM state after DCBX changes when RDMA is enabled; it is a no-op stub otherwise.
- `qed_roce_setup()`, `qed_roce_stop()`, and `qed_roce_init_hw()` manage RoCE setup, shutdown wait, and parser/hardware initialization.
- `qed_roce_alloc_cid()` allocates the RoCE CID pair used by a QP.
- `qed_roce_destroy_qp()`, `qed_roce_query_qp()`, and `qed_roce_modify_qp()` implement QP operations for common RDMA code.

## Control Flow
The header itself has no runtime control flow except the `CONFIG_QED_RDMA` conditional around `qed_roce_dpm_dcbx()`. Other prototypes are always declared and expected to be linked when relevant objects are built.

## Dependencies
It depends on Linux type/slab headers and on QED/RDMA structures being visible in the including compilation unit, including `struct qed_hwfn`, `struct qed_ptt`, `struct qed_rdma_qp`, and RDMA parameter structures.

## Integration Points
`qed_rdma.c` includes this header to call RoCE setup, init, stop, CID allocation, and QP operations. `qed_roce.c` implements these declarations.

## Risks
The unconditional prototypes assume build files include RoCE implementation when common RDMA code needs it. Changes to QP parameter structures must remain synchronized with the public RDMA interface and `qed_rdma.h`.

## Test/Build Signals
Compile RDMA-enabled and RDMA-disabled configurations to validate the DPM stub and real RoCE declarations. Link success confirms `qed_roce.c` is included whenever the non-stub prototypes are referenced.
