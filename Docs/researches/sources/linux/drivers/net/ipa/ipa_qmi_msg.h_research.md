# Research: sources/linux/drivers/net/ipa/ipa_qmi_msg.h

## Purpose
`ipa_qmi_msg.h` defines IPA QMI message IDs, size constants, C message structures, nested memory range structures, platform enum values, and extern declarations for the QMI element descriptor arrays.

## Important APIs/Data Structures
Message IDs include modem-to-AP `IPA_QMI_INDICATION_REGISTER`, AP-to-modem `IPA_QMI_INIT_DRIVER`, AP indication `IPA_QMI_INIT_COMPLETE`, and modem-to-AP `IPA_QMI_DRIVER_INIT_COMPLETE`. Structures include standard-response wrappers, `ipa_driver_init_complete_req`, `ipa_init_complete_ind`, `ipa_mem_bounds`, `ipa_mem_array`, `ipa_mem_range`, the large `ipa_init_modem_driver_req`, and `ipa_init_modem_driver_rsp`.

`struct ipa_init_modem_driver_req` carries platform type, modem header table bounds, route/filter table starts, modem memory range, AP control endpoint, UC load skip flag, processing context bounds, hash table info, and IPA v4+ stats locations.

## Control Flow
The header is not a runtime controller. It defines the structures that `ipa_qmi.c` fills and the schemas that `ipa_qmi_msg.c` exports to the QMI core. Size constants are passed to QMI send/receive APIs.

## Dependencies
It includes Linux types and Qualcomm QMI definitions. It is intentionally restricted to `ipa_qmi` and `ipa_qmi_msg.c` consumers, reducing exposure of QMI wire-format details.

## Integration Points
`ipa_qmi.c` uses this header to construct INIT_DRIVER, responses, and indications. `ipa_qmi_msg.c` mirrors every structure with QMI element arrays. The fields are populated from IPA memory configuration, endpoint maps, modem route count, IPA version, and UC state.

## Risks
The size constants must match encoded TLV maxima, not simply `sizeof(struct)`. Optional valid flags must stay adjacent semantically to their values in both structures and descriptors. End values in `ipa_mem_bounds` may represent either byte end offsets or maximum indexes, depending on field.

## Test/Build Signals
Build failures expose descriptor/structure mismatches. Runtime QMI transaction failures or modem non-readiness are the main signals for schema or size errors.
