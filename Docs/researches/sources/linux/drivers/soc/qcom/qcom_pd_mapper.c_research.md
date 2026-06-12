# Research: sources/linux/drivers/soc/qcom/qcom_pd_mapper.c

## Purpose
`qcom_pd_mapper.c` implements an in-kernel Qualcomm Protection Domain Mapper service. It exposes a SERVREG location QMI server over QRTR, backed by static SoC-specific maps from service names to protection-domain names and instance IDs. This can replace or supplement a userspace daemon for clients that query where subsystem services live.

## Important APIs/Data Structures
`struct qcom_pdm_domain_data` is the static input model: a domain path, an instance ID, and a NULL-terminated list of additional service names. Runtime state is normalized into `struct qcom_pdm_service`, each with a list of `struct qcom_pdm_domain`. `struct qcom_pdm_data` holds a refcounted singleton, a `struct qmi_handle`, and the service list.

The QMI handlers are `qcom_pdm_get_domain_list()` for `SERVREG_GET_DOMAIN_LIST_REQ` and `qcom_pdm_pfr()` for local process-failure reports. `qcom_pdm_msg_handlers` binds request IDs to QMI element descriptors from `qcom_pdr_msg.c`.

## Control Flow
The auxiliary driver probes on `"qcom_common.pd-mapper"`. Under `qcom_pdm_mutex`, it starts one global mapper if none exists, otherwise increments its refcount. Startup selects the current machine from `qcom_pdm_domains` via `of_machine_get_match()`, initializes a QMI handle with SERVREG handlers, folds each static domain into the service/domain runtime lists, and registers QMI service `QMI_SERVICE_ID_SERVREG_LOC` with version `0x101` and instance `0`.

For a domain-list request, the handler computes the requested offset, initializes a success response, finds the requested service, and copies matching domains into the bounded response array while reporting total domain count. It then sends a QMI response with `qmi_send_response()`. Remove decrements the singleton refcount and releases the QMI handle and domain lists on the final user.

## Dependencies
The mapper depends on the auxiliary bus, OF machine matching, linked lists, refcounts, QMI helpers from `qmi_interface.c`, QMI descriptors from `qcom_pdr_msg.c`, and structures/constants from `pdr_internal.h`. Within the listed files, its direct runtime dependency is the QMI send/receive path.

## Integration Points
It registers as an auxiliary driver rather than a platform driver, so a separate common Qualcomm device creates the auxiliary device. It participates in QRTR/QMI name service as a SERVREG_LOC server, allowing remote or local QMI clients to query service-domain mappings. The static compatible table ties behavior to the root SoC compatible string, and the service names include common consumers such as audio, GPS, WLAN firmware, PDR enablement, and TMS servreg.

## Risks
The mapping database is static; missing or wrong SoC entries produce incorrect discovery behavior. Duplicate domain insertion returns `-EBUSY` and aborts startup, so overlapping service/domain combinations in a table are fatal. `qcom_pdm_get_domain_list()` uses bounded response arrays, but the offset logic compares the absolute index to `SERVREG_DOMAIN_LIST_LENGTH` rather than `offset + length`; pagination behavior should be checked carefully if a service ever has many domains. Unsupported platforms return `-ENODEV`, expecting userspace to provide equivalent functionality.

## Test/Build Signals
The file builds as `module_auxiliary_driver(qcom_pdm_drv)` and exports no symbols. Runtime signals include successful QMI handle creation, server registration, and SERVREG domain-list responses with expected domain paths for the matched machine compatible. There are debug logs for found domains and warning logs for PFR crash reports. No in-file self-test exists.
