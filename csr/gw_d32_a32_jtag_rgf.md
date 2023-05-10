# `gw_d32_a32_jtag_rgf`

*Gateway from jtag with 32b Data and 32b Addr*

## Registers

### addr (`gw_addr`)

Offset - [0x00000000]


32bits


| Field name | Bits | SW/HW Access | Reset | Description |
| ---------- | ---- | ------------ | ----- | ----------- |
| addr | 31:0 | RW/R | 0 | *No description* |

### req (`gw_req`)

Offset - [0x00000010]


32bits


| Field name | Bits | SW/HW Access | Reset | Description |
| ---------- | ---- | ------------ | ----- | ----------- |
| cmd | 0:0 | RW/R | 0 | *0=rd, 1=wr* |
| val | 1:1 | W1S/R | 0 | *Set by sw to launch transaction. Cleared by hw after request taken and another may be programmed* |
| rd_rsp_val | 2:2 | W1C/R | 0 | *Set by hw when read response is available in gw_rsp_data reg* |
| rd_rsp_err | 3:3 | W1C/R | 0 | *Error for read request* |
| wr_rsp_err | 4:4 | W1C/R | 0 | *Error for write request* |
| rsp_cnt | 12:5 | W1C/R | 0 | *Counter for responses.  Incremented by HW when a response is received* |

### reqd (`gw_req_data`)

Offset - [0x00000020]


32bits


| Field name | Bits | SW/HW Access | Reset | Description |
| ---------- | ---- | ------------ | ----- | ----------- |
| data | 31:0 | RW/R | 0 | *No description* |

### rspd (`gw_rsp_data`)

Offset - [0x00000030]


32bits


| Field name | Bits | SW/HW Access | Reset | Description |
| ---------- | ---- | ------------ | ----- | ----------- |
| data | 31:0 | RO/RW | 0 | *No description* |
