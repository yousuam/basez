# basez
Measuring Latency of RPC Providers on Base Python Example:
import time
for url in ["https://mainnet.base.org", "https://base.publicnode.com"]:
    t = time.time()
    w3 = Web3(Web3.HTTPProvider(url))
    w3.eth.block_number
    print(url, "latency:", time.time() - t)
