# Research: sources/linux/samples/qmi/qmi_sample_client.c

## Purpose
Implement a sample Qualcomm QMI client that discovers the test service over QRTR and exposes debugfs files for ping and data transactions.

## Important APIs/Data Structures
Important message structures are `test_name_type_v01`, `test_ping_req_msg_v01`, `test_ping_resp_msg_v01`, `test_data_req_msg_v01`, and `test_data_resp_msg_v01`, each described by `qmi_elem_info` TLV tables. Runtime state is `struct qmi_sample`, containing a `qmi_handle` and debugfs dentries.

## Control Flow
Module init creates `/sys/kernel/debug/qmi_sample`, registers a platform driver, initializes a lookup QMI handle, and calls `qmi_add_lookup`. `new_server` creates a platform device carrying a QRTR socket address. Probe initializes a QMI handle, connects to the service port, and creates `data` and `ping` debugfs files. Writes to `ping` send a request and rely on `ping_pong_cb`; writes to `data` allocate request/response buffers and validate echoed data.

## Dependencies
Depends on debugfs, platform devices, QRTR sockets, and `<linux/soc/qcom/qmi.h>`.

## Integration Points
Bridges QMI service discovery, kernel sockets, platform-driver lifetime, and debugfs user triggers.

## Risks
The sample trusts debugfs writers and uses large allocations for data requests. The handler entry sets `decoded_size` to the request type size for a response, which is suspicious for maintenance.

## Test/Build Signals
Builds via `CONFIG_SAMPLE_QMI_CLIENT`. Runtime signals are debugfs entries named by `node:port`, successful writes, and kernel log errors on mismatches.
