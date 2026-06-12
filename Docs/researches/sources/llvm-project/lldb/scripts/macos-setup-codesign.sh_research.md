# Research: sources/llvm-project/lldb/scripts/macos-setup-codesign.sh

## Purpose
This macOS shell script creates and installs a self-signed `lldb_codesign` certificate for code signing LLDB/debugging components that need task-for-pid permissions.

## Important APIs/data structures
The script uses `CERT=lldb_codesign`, an `error` helper that exits on failure, and a `cleanup` trap that removes temporary OpenSSL template/certificate/key files. The generated OpenSSL config includes code-signing key usage extensions.

## Control flow
It first checks the system keychain for an existing matching certificate. If absent, it writes an OpenSSL request template, generates a long-lived self-signed RSA certificate and key, installs the certificate as trusted for code signing in the system keychain, imports the key, kills `taskgated`, and exits success.

## Dependencies
It depends on Bash, macOS `security`, `openssl`, `sudo`, `/Library/Keychains/System.keychain`, `$TMPDIR`, and `pkill`. It must run on macOS with permission to modify the system keychain.

## Integration points
The certificate supports LLDB development workflows that require signing debugserver/lldb-server or related binaries. It is a setup helper outside the normal build graph.

## Risks
The script modifies the system keychain and imports an unencrypted private key with broad application access (`-A`). It requires sudo and can affect system debugging authorization by restarting `taskgated`. `$TMPDIR` must be set and writable.

## Test/build signals
Success is either detecting an existing `lldb_codesign` certificate or completing certificate/key installation. A practical validation is that codesign can use `lldb_codesign` and LLDB can attach where code-signing permission is required.
