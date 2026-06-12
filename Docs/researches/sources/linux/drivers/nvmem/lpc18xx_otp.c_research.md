# Research: sources/linux/drivers/nvmem/lpc18xx_otp.c

## Purpose
Exposes the small LPC18xx/LPC43xx OTP register area as a read-only NVMEM device.

## Important APIs/data structures
`struct lpc18xx_otp` holds the MMIO base. Constants define four banks, four 32-bit words per bank, and total OTP size. `lpc18xx_otp_read()` copies 32-bit words from MMIO into the caller buffer.

## Control flow
Probe allocates private state, maps the only resource, fills the static NVMEM config with size, device, and private data, then registers the read-only provider. Reads convert byte offset and length into word index/count and read each word.

## Dependencies
Uses platform MMIO mapping, NVMEM provider registration, OF matching, and relaxed readl-style MMIO.

## Integration points
Matches `nxp,lpc1850-otp`; NVMEM cells can expose part IDs, keys, and control data described by board DT.

## Risks
The bounds check compares word count against a byte-size-derived expression and can be confusing; callers rely on NVMEM stride/word sizing to avoid partial access. There is no write support despite OTP write TODO comments.

## Test/build signals
Successful build produces `lpc18xx_otp` platform driver. Runtime success is visible through a 64-byte read-only NVMEM device.
