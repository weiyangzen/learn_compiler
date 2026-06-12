# Research: sources/linux/drivers/crypto/intel/qat/qat_common/adf_gen4_pfvf.c

## Purpose
This file implements the generation-4 PF/VF mailbox transport for the PF side. Compared with gen2, the wire format is simpler: one register per direction, a larger message payload, and ACK by clearing a single interrupt bit.

## Important APIs/Data Structures
- `csr_gen4_fmt`: defines message-type and message-data bitfields for `adf_pfvf_csr_msg_of()` / `adf_pfvf_message_of()`.
- Offset helpers: `adf_gen4_pf_get_pf2vf_offset()` and `adf_gen4_pf_get_vf2pf_offset()`.
- Interrupt helpers: `adf_gen4_enable_vf2pf_interrupts()`, `adf_gen4_disable_all_vf2pf_interrupts()`, `adf_gen4_disable_pending_vf2pf_interrupts()`.
- Transport helpers: `adf_gen4_pfvf_send()` and `adf_gen4_pfvf_recv()`.
- `adf_gen4_init_pf_pfvf_ops()`: installs the PF-side ops table.

## Control Flow
Send path: encode the message, lock the CSR, write it with `ADF_PFVF_INT`, then poll until the far side clears that bit. Receive path: read the CSR, reject spurious interrupts, ACK immediately by clearing the interrupt bit, then decode and return the message. The pending-interrupt masking helper uses the same disable-all / re-enable-selected workaround pattern as gen2 to avoid lost interrupts during races.

## Dependencies
The file depends on generic PF/VF helpers in `adf_pfvf_utils.h` and protocol types from `adf_pfvf_pf_proto.h`, plus PMISC register offsets from `adf_gen4_hw_data.h`.

## Integration Points
The generated ops table is consumed by common PF/VF infrastructure. This file only exposes PF-side ops, unlike gen2 which also had a VF-side initializer in this subset.

## Risks
There is no compatibility-specific in-use pattern like gen2, so mailbox correctness depends entirely on the one-register-per-direction hardware contract. ACK timeout still exists and only logs debug output. The code ignores the `compat_ver` argument in receive, which is acceptable only if the gen4 transport format is stable across supported versions.

## Test/Build Signals
This path is guarded by `CONFIG_PCI_IOV` in the header. Runtime signals include successful message exchange with VFs and correct interrupt masking under concurrent mailbox traffic.
