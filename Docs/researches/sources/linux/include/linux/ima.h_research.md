# Research: sources/linux/include/linux/ima.h

## Purpose
Declares the Integrity Measurement Architecture hooks visible to the rest of the kernel, with no-op or error stubs when IMA features are disabled.

## Important APIs/Data Structures
Exports hash/query functions, critical-data measurement, kexec buffer handling, appraisal parsing/status, architecture policy lookup, and signature-appraisal checks. Conditional blocks cover `CONFIG_IMA`, `CONFIG_IMA_KEXEC`, `CONFIG_HAVE_IMA_KEXEC`, `CONFIG_IMA_APPRAISE`, and trusted keyring support.

Structures: `struct linux_binprm`, `struct kimage`.
Representative prototypes/inlines: `extern enum hash_algo ima_get_current_hash_algo(void);`; `extern int ima_file_hash(struct file *file, char *buf, size_t buf_size);`; `extern int ima_inode_hash(struct inode *inode, char *buf, size_t buf_size);`; `extern void ima_kexec_cmdline(int kernel_fd, const void *buf, int size);`; `extern void ima_appraise_parse_cmdline(void);`; `extern void ima_add_kexec_buffer(struct kimage *image);`; `extern void ima_kexec_post_load(struct kimage *image);`; `int __init ima_free_kexec_buffer(void);`; `int __init ima_get_kexec_buffer(void **addr, size_t *size);`; `int ima_validate_range(phys_addr_t phys, size_t size);`.

## Control Flow
Callers invoke IMA hooks at file, inode, kexec, or critical-data points; enabled builds perform measurements/appraisal, while disabled builds return stable negative errors or false/null defaults.

## Dependencies
- Direct includes: `linux/kernel_read_file.h`, `linux/fs.h`, `linux/security.h`, `linux/kexec.h`, `linux/secure_boot.h`, `crypto/hash_info.h`.
- Configuration gates observed: `CONFIG_HAVE_IMA_KEXEC`, `CONFIG_IMA`, `CONFIG_IMA_APPRAISE`, `CONFIG_IMA_APPRAISE_BOOTPARAM`, `CONFIG_IMA_KEXEC`, `CONFIG_IMA_SECURE_AND_OR_TRUSTED_BOOT`, `CONFIG_INTEGRITY_TRUSTED_KEYRING`.

## Integration Points
Ties VFS/file loading, kexec, secure boot, crypto hash algorithms, and LSM/security policy into integrity measurement.

## Risks
Callers must tolerate disabled-feature stubs. Buffer sizing for hashes and digest output is caller-owned, and kexec paths differ across configuration combinations.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
