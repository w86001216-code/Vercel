	
version	2
builds	
0	
src	"package.json"
use	"@vercel/next"
routes	
0	
src	"/api/(.*)"
dest	"/api/index.js"
env	
STRIPE_PUBLIC_KEY	"@stripe_public_key"
