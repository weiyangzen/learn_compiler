# Research: sources/linux/net/bluetooth/hci_conn.c

## Purpose

`hci_conn.c` manages Bluetooth HCI connection objects and per-connection transport behavior. It creates, links, tears down, and queries BR/EDR ACL, SCO/eSCO, LE ACL, CIS, BIS, and PA connections, then maps upper-layer security, QoS, PHY, timestamping, and disconnect requests into HCI commands and connection-state transitions.

## Important APIs and Data Structures

- Connection lifecycle APIs include `hci_conn_add_unset()`, `hci_conn_add()`, `hci_conn_del()`, `hci_conn_failed()`, `hci_conn_set_handle()`, `hci_conn_hash_flush()`, and `hci_abort_conn()`.
- Outgoing connection APIs include `hci_connect_acl()`, `hci_connect_le()`, `hci_connect_le_scan()`, `hci_connect_sco()`, `hci_connect_cis()`, `hci_connect_bis()`, and `hci_pa_create_sync()`.
- ISO binding and setup APIs include `hci_bind_cis()`, `hci_bind_bis()`, `hci_conn_big_create_sync()`, `hci_iso_setup_path()`, `hci_le_create_cis_pending()`, and `hci_past_bis()`.
- Security and link-control APIs include `hci_conn_security()`, `hci_conn_check_link_mode()`, `hci_conn_check_secure()`, `hci_conn_switch_role()`, `hci_conn_enter_active_mode()`, `hci_conn_get_phy()`, and `hci_conn_set_phy()`.
- Per-connection channels and TX completion tracking are represented by `struct hci_chan`, `struct hci_link`, and the connection `tx_q`; helpers include `hci_chan_create()`, `hci_chan_del()`, `hci_conn_tx_queue()`, and `hci_conn_tx_dequeue()`.
- Local helper structures include `struct sco_param`, `struct conn_handle_t`, `struct le_conn_update_data`, and `struct iso_list_data`.

## Control Flow

Connection creation funnels through `__hci_conn_add()`, which validates controller MTUs/capability for the requested link type, resolves LE identity addresses through IRKs, initializes default state, queues, delayed work, cleanup callbacks, sysfs, and hash insertion, then notifies the controller owner for non-SCO links. Unset handles are allocated from `hdev->unset_handle_ida` until an HCI event supplies a real handle through `hci_conn_set_handle()`.

Outgoing ACL and LE connections either reuse an existing hash entry or allocate a new unset-handle connection, store security and timeout intent, and call the synchronous HCI connection helpers through the device command path. LE scan-based connection setup places `hci_conn_params` on the pending LE connection list and lets passive scanning discover a current address; `hci_connect_le_scan_cleanup()` unwinds those pending params after success, cancel, or failure.

SCO/eSCO setup depends on an ACL parent. `hci_connect_sco()` creates or reuses the parent ACL, creates a child SCO/eSCO link, and either starts setup immediately or defers it until the ACL exits sniff mode. Setup chooses classic Add SCO, Setup Synchronous Connection, or Enhanced Setup Synchronous Connection, using codec and packet parameter fallback tables for CVSD, mSBC, and transparent audio.

ISO unicast and broadcast flows bind or create CIS/BIS/PA connection objects, allocate CIG/CIS/BIG/BIS identifiers, normalize QoS, set CIG parameters, start periodic advertising, create BIGs, create CISes, and tear down BIG/CIG/PA resources when the final related connection is removed. Parent/child relationships are maintained by `hci_conn_link()` and cleaned recursively by `hci_conn_unlink()`.

Teardown uses `hci_disconnect()` or `hci_abort_conn()` to send/cancel controller procedures, then event or failure paths call `hci_conn_del()`. Deletion cancels delayed work, restores flow-control credits for unsignaled packets, purges queues, removes hash/sysfs/debugfs state, runs type-specific cleanup callbacks, drops parent links, and dequeues pending command-sync callbacks tied to the connection pointer.

## Dependencies

The file depends on kernel list, workqueue, IDA, RCU, SKB, timestamping, and debugfs primitives. It includes Bluetooth core definitions, L2CAP, ISO, management, SMP, and EIR interfaces. It calls HCI command send/sync helpers, connection hash lookup/list walkers, management notifications, SMP security, L2CAP/SCO/ISO callbacks, advertising helpers, and controller capability predicates exposed through HCI core headers.

## Integration Points

`hci_core.c` owns `struct hci_dev`, device queues, command submission, packet scheduling, and hash flushing used here. Connection events from the HCI event path are expected to drive state changes, handle assignment, security completion, number-of-completed-packets credit return, and final disconnect confirmation. Upper protocols integrate through `hci_chan` for ACL/LE data, SCO and ISO receive/send paths, and security callbacks. Management integration appears in connect-failed notifications, advertising re-enable, connection-parameter reporting, and PHY/security state exposure.

## Risks

Many helpers require `hdev->lock`, RCU read-side protection, or command-sync serialization; calling them outside the expected context can race connection deletion, parent/child unlinking, or pending LE action lists. Reference counts are delicate because connections are held by params, links, channels, delayed work, and command-sync callbacks. Flow-control credit restoration in `hci_conn_del()` must avoid overfilling shared ACL/LE/ISO pools. LE address resolution can leave temporary RPAs in connection objects until cleanup maps back to identity addresses. ISO BIG/CIG cleanup is shared across multiple child connections, so premature cleanup can affect unrelated BIS/CIS users. Security decisions depend on key type, encryption state, key size, and Secure Connections flags; weakening checks can violate requested security levels.

## Test and Build Signals

Build signals are clean compilation of Bluetooth HCI, L2CAP, SCO, ISO, SMP, and management code paths with LE, BR/EDR, debugfs, and ISO-capable configurations. Runtime signals include successful ACL/LE/SCO/CIS/BIS connection creation and teardown, no leaked unset handles or connection refs, correct command cancellation on aborts, passive-scan retries after LE failures, expected management connect-failed/new-parameter events, stable TX credit accounting under packet completion, and correct security outcomes for low, medium, high, and FIPS link requirements.
