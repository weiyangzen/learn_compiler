# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_csr.c

## Purpose
This file implements fbnic CSR dump support and CSR register self-tests. It provides ethtool/devlink-style register snapshot sizing and collection, including special handling for RPC RAM windows, and validates writable/readable register bit behavior for queue CSRs.

## Important APIs/Data Structures
`struct fbnic_csr_bounds` stores inclusive-start/exclusive-end register section bounds. `fbnic_csr_sects[]` lists CSR sections to dump, ending with `RPC_RAM`, which requires non-linear special handling. RPC RAM constants define dwords per entry and entry counts for action TCAM, MAC DA TCAM, outer IP source/destination TCAM, inner IP source/destination TCAM, and RSS table.

`fbnic_csr_get_regs()` exports the register dump, `fbnic_csr_regs_len()` returns the required u32 count, and `fbnic_csr_regs_test()` exports register self-test status. `struct fbnic_csr_reg_test_data` describes testable queue registers by base register, stride, array length, readable mask, and writable mask. `pattern_test[]` enumerates queue control, pointer, size, and base-address registers across TWQ, TCQ, RCQ, and BDQ queues.

## Control Flow
`fbnic_csr_get_regs()` sets `regs_version` to 1, writes start/end metadata for each linear CSR section except RPC RAM, reads each register with `rd32()`, then delegates RPC RAM capture to `fbnic_csr_get_regs_rpc_ram()`. The RPC RAM helper writes section metadata and iterates each logical table with its register macro and per-entry dword count. It updates the caller's data pointer and the caller warns if the number of written dwords differs from `fbnic_csr_regs_len()`.

`fbnic_csr_regs_len()` sums each section length plus two metadata dwords. The self-test iterates every `pattern_test` item and each queue instance, then `fbnic_csr_reg_pattern_test()` writes four bit patterns masked by the writable mask, reads back, masks by the readable mask, logs mismatches, and returns the failing register or success.

## Dependencies
The file includes `fbnic.h` and uses CSR register range macros, table accessor macros, queue stride/register masks, `rd32()`/`wr32()`, `dev_err()`, and `enum fbnic_reg_self_test_codes` from fbnic CSR headers. It depends on hardware being quiesced for the destructive register test, as documented in the file comment.

## Integration Points
The prototypes are declared in `fbnic.h` and are likely consumed by ethtool register dump and self-test paths. The dump layout is versioned by `regs_version` and includes start/end pairs before data so user-space decoders can identify sections. The self-test returns register numbers as error codes, enabling caller result arrays to report a precise failing CSR.

## Risks
`fbnic_csr_regs_len()` assumes the `RPC_RAM` section length in `fbnic_csr_sects[]` matches the special-case table dump length; if CSR macros drift, the WARN in `fbnic_csr_get_regs()` catches but does not prevent buffer misuse by a caller that allocated the wrong size. The self-test writes hardware registers and expects the interface offline and reset afterward. Incorrect read/write masks can report false failures or miss sticky/reserved-bit issues.

## Test/Build Signals
Build signals include all CSR macros resolving and exported prototypes matching `fbnic.h`. Runtime signals include register dumps with `regs_version == 1`, no length WARN, stable RPC RAM table capture, self-test success on offline hardware, and useful `dev_err()` output naming the failed register and expected/actual values on failures.
