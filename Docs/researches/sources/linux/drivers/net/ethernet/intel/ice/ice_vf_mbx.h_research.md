# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_vf_mbx.h

## Purpose
`ice_vf_mbx.h` declares the VF mailbox API and the asynchronous mailbox abuse threshold used by the PF/VF communication path. It also provides safe stubs for builds without PCI IOV.

## Important APIs/Data Structures
The key constant is `ICE_ASYNC_VF_MSG_THRESHOLD`, set to 63 pending asynchronous VF messages. Declared APIs include `ice_aq_send_msg_to_vf`, `ice_conv_link_speed_to_virtchnl`, `ice_mbx_vf_dec_trig_e830`, `ice_mbx_vf_clear_cnt_e830`, `ice_mbx_vf_state_handler`, `ice_mbx_clear_malvf`, `ice_mbx_init_vf_info`, and `ice_mbx_init_snapshot`.

## Control Flow
The header uses `#ifdef CONFIG_PCI_IOV` to select real declarations or inline stubs. In non-SR-IOV builds, sending messages and converting link speed return `0`, snapshot initialization is empty, and the E830 decrement hook is empty.

## Dependencies
It includes `ice_type.h` and `ice_controlq.h` for hardware, mailbox, and control queue types. The implementations rely on virtchnl constants even though this header primarily exposes ice-side types.

## Integration Points
`ice_vf_mbx.c` implements the real API. VF reset and initialization code uses the clear/init functions. Virtchnl send paths use `ice_aq_send_msg_to_vf`, while mailbox interrupt handling uses the state handler and E830 decrement hook.

## Risks
Because non-PCI-IOV stubs return success-like values, callers in generic code must ensure they do not rely on mailbox side effects when SR-IOV is disabled. The threshold is a shared policy knob; changing it affects malicious-VF detection sensitivity across the driver.

## Test/Build Signals
Compile with `CONFIG_PCI_IOV=y` and `n`. Runtime checks should cover PF-to-VF message delivery, link speed reporting, mailbox overflow detection, and E830 in-flight counter clear/decrement behavior.
