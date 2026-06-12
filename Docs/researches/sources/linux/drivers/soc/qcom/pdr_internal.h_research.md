# Research: sources/linux/drivers/soc/qcom/pdr_internal.h

## Purpose
This header defines the private Qualcomm service-registry QMI protocol contract used by `pdr_interface.c`. It collects message IDs, maximum encoded lengths, payload structures, and external QMI encoding table declarations.

## Important APIs/data structures
The header does not export callable functions. It defines message IDs for register-listener, get-domain-list, state-updated indication, set-ack, restart-PD, and locator PFR messages. Payload structures include `servreg_location_entry`, get-domain-list request/response, register-listener request/response, restart-PD request/response, state-updated indication, set-ack request/response, and locator PFR request/response.

The structs use `SERVREG_NAME_LENGTH`, `SERVREG_PFR_LENGTH`, `enum servreg_service_state`, and `struct qmi_response_type_v01` from the public PDR/QMI headers.

## Control flow
There is no runtime control flow in this header. Its constants and structs drive the QMI transactions in `pdr_interface.c`: lookup requests populate `servreg_get_domain_list_req`, listener registration uses `servreg_register_listener_req`, indications decode into `servreg_state_updated_ind`, restart uses `servreg_restart_pd_req`, and acknowledgements use `servreg_set_ack_req`.

## Dependencies
The only direct include is `<linux/soc/qcom/pdr.h>`, which supplies public service registry sizes, states, QMI service IDs, and QMI-related declarations. The `extern const struct qmi_elem_info ...` declarations must be satisfied by the service-registry QMI encoding implementation elsewhere in the build.

## Integration points
This header is an internal ABI boundary between the PDR helper and generated/static QMI encoder tables. The max-length constants are passed to `qmi_handle_init()` and `qmi_send_request()`, so they must remain synchronized with the structures and elem-info arrays.

## Risks
Message ID `0x24` is used for both `SERVREG_RESTART_PD_REQ` and `SERVREG_LOC_PFR_REQ`, which is protocol-specific and easy to misuse. Any mismatch between struct layout, max length, and elem-info arrays can cause QMI decode/encode failures. String fields include one byte for NUL termination, but QMI payloads still need length validation at use sites.

## Test/build signals
Build success requires every declared elem-info symbol to resolve. Runtime PDR tests indirectly validate this header when domain-list, register-listener, restart, indication, and ack messages encode and decode successfully.
