# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/cn10k_ipsec.h

## Purpose

This header defines CN10K IPsec offload constants, CPT LF register offsets, CPT instruction/result formats, outbound SA layout, offload state, and public function prototypes or stubs. It is the shared contract between the IPsec implementation and the rest of the NIC TX/feature code.

## Important APIs/Data Structures

- `DECLARE_STATIC_KEY_FALSE(cn10k_ipsec_sa_enabled)` declares the static branch used to optimize TX paths when no SA is active.
- CPT instruction queue constants define instruction size, queue length, extra reserved entries, group memory size, and flow-control length.
- Register macros such as `CN10K_CPT_LF_CTL`, `CN10K_CPT_LF_INPROG`, `CN10K_CPT_LF_Q_BASE`, and `CN10K_CPT_LF_NQX(a)` address CPT LF CSRs.
- `enum cn10k_cpt_comp_e` defines CPT completion codes.
- `struct cn10k_ipsec` stores CPT I/O address, state, instruction queue, SA size/count, and SA workqueue.
- `struct cn10k_tx_sa_s`, `struct cpt_inst_s`, `struct cpt_res_s`, and `struct cpt_sg_s` define hardware data formats.
- Public APIs include init/cleanup, ethtool control, IPsec SG construction, and transmit helpers, with no-op stubs when `CONFIG_XFRM_OFFLOAD` is disabled.

## Control Flow

The header has no standalone control flow. Compile-time control flow uses `#ifdef CONFIG_XFRM_OFFLOAD`: enabled builds expose real function declarations implemented in `cn10k_ipsec.c`; disabled builds provide inline stubs that return success or pass-through values so callers can compile without the offload object.

## Dependencies

- Includes Linux types and relies on network, XFRM, SKB, and NIC structures declared elsewhere.
- Uses block address encoding from RVU definitions through `BLKTYPE_CPT` and `RVU_FUNC_BLKADDR_SHIFT`.
- Depends on bitfield masks such as `GENMASK_ULL()` from included kernel headers in consumers.

## Integration Points

- `struct otx2_nic` embeds `struct cn10k_ipsec` and uses the state in feature, cleanup, and TX paths.
- TX descriptor code uses `struct cpt_sg_s` and `struct cpt_inst_s` layout to place CPT descriptors beside NIX SQEs.
- XFRM feature setup calls the declared init and ethtool functions.
- The CPT register macros are consumed by CPT LF initialization and doorbell flush paths.

## Risks

- Hardware structures are bitfield-heavy and must match the CPT microcode/hardware ABI exactly.
- Stub behavior returns success for init/ethtool and true for transmit helper paths; callers must still gate real offload behavior on features/config.
- Queue size constants encode hardware requirements such as extra free entries; changing them can cause CPT queue stalls.
- Register macros are formed from RVU block addressing, so any base encoding mismatch affects all CPT accesses.

## Test/Build Signals

- Build signal: both `CONFIG_XFRM_OFFLOAD=y/m` and disabled builds compile because this header supplies declarations or stubs.
- Runtime signal: supported devices allocate CPT IQs of the expected size and use completion codes defined here.
- Failure signal: incorrect CPT completions, queue pointer mismatches, or unresolved symbols in non-XFRM builds point to header contract issues.
