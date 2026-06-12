# Research: sources/linux/net/bluetooth/smp.h

## Purpose
`smp.h` is the local Bluetooth SMP protocol contract. It defines on-wire command opcodes and packed command payloads, error reason codes, key size bounds, stored LTK type helpers, and prototypes for SMP operations exported to the rest of the Bluetooth stack.

## Important APIs and Data Structures
The packed wire structures mirror SMP PDUs: `smp_command_hdr`, `smp_cmd_pairing`, `smp_cmd_pairing_confirm`, `smp_cmd_pairing_random`, `smp_cmd_pairing_fail`, `smp_cmd_encrypt_info`, `smp_cmd_initiator_ident`, `smp_cmd_ident_info`, `smp_cmd_ident_addr_info`, `smp_cmd_sign_info`, `smp_cmd_security_req`, `smp_cmd_public_key`, `smp_cmd_dhkey_check`, and `smp_cmd_keypress_notify`.

Constants define SMP command codes from Pairing Request through Keypress Notify, IO capability values, OOB flags, key distribution bits, authentication requirement bits, pairing failure reasons, and min/max encryption key sizes.

Internal LTK type constants identify STK, legacy LTK, responder LTK, P-256 Secure Connections LTK, and P-256 debug-key LTK. `smp_ltk_is_sc()` and `smp_ltk_sec_level()` convert stored key metadata into security semantics.

`enum smp_key_pref` lets callers of `smp_sufficient_security()` decide whether STKs may satisfy a security request or whether an LTK is required.

## Control Flow
The header itself has no runtime control flow, but it defines the command and reason-code vocabulary consumed by `smp.c` command dispatch and pairing state transitions. The inline LTK helpers use key type and authentication bits to derive whether the key is Secure Connections and which Bluetooth security level it satisfies.

The exported function prototypes form the external SMP lifecycle: registration, unregistration, security escalation, user replies, pairing cancellation, IRK/RPA/OOB generation, and BR/EDR SMP forcing.

## Dependencies
The file assumes Bluetooth core types such as `struct hci_dev`, `struct hci_conn`, `struct smp_ltk`, `bdaddr_t`, and security level constants are visible through including compilation units. Packed structures use Linux integer types such as `__u8`, `__le16`, and `__le64`.

Conditional selftest exposure depends on `CONFIG_BT_SELFTEST_SMP`; without it, `bt_selftest_smp()` is an inline no-op returning success.

## Integration Points
`smp.c` is the primary implementation user. Bluetooth connection management, HCI core, privacy resolution, management command handling, and L2CAP security paths include this header to call SMP helpers or interpret stored key security.

The command structs are tied to Bluetooth SMP wire format and are used when pulling data from or writing data to L2CAP fixed-channel sk_buffs.

## Risks
Because the structures are packed wire ABI, changing field order, size, or constants would break interoperability. Helper semantics for `smp_ltk_sec_level()` must remain aligned with Bluetooth security policy, especially the FIPS level assigned to authenticated Secure Connections keys.

The header references `struct smp_ltk` fields without defining the structure, so include ordering and type visibility matter for compile units using the inline helpers.

## Test and Build Signals
Build coverage comes from Bluetooth objects that include `smp.h`, especially `smp.c` and HCI connection logic. Protocol conformance tests should verify PDU sizes, opcode dispatch, failure reason mapping, key size limits, and security level decisions for authenticated/unauthenticated legacy and Secure Connections LTKs.
