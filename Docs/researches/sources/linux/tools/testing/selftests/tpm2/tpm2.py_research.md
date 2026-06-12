# Research: sources/linux/tools/testing/selftests/tpm2/tpm2.py

## Purpose
This Python module is a minimal TPM2 command encoder/client used by TPM2 selftests. It builds TPM command byte streams, sends them to `/dev/tpm0` or `/dev/tpmrm0`, decodes response codes, and exposes helper methods for PCR, policy, seal/unseal, capabilities, and context management.

## Important APIs and Data Structures
It defines TPM constants, response-code maps, `ProtocolError`, algorithm lookup errors, marshaling classes `AuthCommand`, `SensitiveCreate`, and `Public`, plus `Client`. `Client` supports flags for debug, resource-manager spaces, and nonblocking I/O, and methods such as `send_cmd()`, `read_pcr()`, `extend_pcr()`, `start_auth_session()`, `policy_pcr()`, `policy_password()`, `get_policy_digest()`, `flush_context()`, `create_root_key()`, `seal()`, `unseal()`, `reset_da_lock()`, `get_cap()`, and `get_cap_pcrs()`.

## Control Flow
Client construction opens the selected TPM device and optionally sets `O_NONBLOCK`. Each operation packs a TPM command with `struct.pack`, calls `send_cmd()`, and unpacks selected response fields. Higher-level flows create a parent key, create sealed data, load the object, authorize by password or policy session, unseal, and flush transient handles.

## Dependencies
It depends on Python standard modules `hashlib`, `os`, `struct`, `fcntl`, `select`, and device-file TPM command semantics. It assumes Linux TPM2 character devices and big-endian TPM wire formats.

## Integration Points
It is imported by `tpm2_tests.py` and copied as `TEST_PROGS_EXTENDED` by the TPM2 Makefile. The shell wrappers invoke unittest classes that use this module.

## Risks
Marshaling is hand-written, so field-size or offset mistakes can create misleading TPM errors. `__del__` assumes `self.tpm` exists, and `UnknownAlgorithmIdError.__str__` references `alg` instead of `self.alg`. Tests mutate PCRs and transient TPM objects and depend on cleanup via `flush_context()`.

## Test/Build Signals
There is no standalone CLI. Build signal is Python import success; runtime signals are unittest pass/fail, `ProtocolError` names, and optional hex dumps when `FLAG_DEBUG` is used.
